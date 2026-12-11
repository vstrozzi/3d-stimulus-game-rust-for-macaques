# Monkey 3D Game — Implementation & Resume Guide

This document is the canonical reference for resuming work on this codebase
from a clean session. Sections 1–6 are an architectural map; sections 7–13
are the original timing/precision notes. Sections 14–15 record recent
changes and known open issues so the next session does not re-discover
them.

---

## 1. Repo Layout

```
monkey_3d_game/
├── Cargo.toml                  workspace root (members: shared, game_node)
├── shared/                     no_std-friendly crate: SHM struct, constants,
│   └── src/
│       ├── lib.rs              SharedMemory + SharedGameState (repr(C), atomics)
│       ├── constants.rs        defaults for every SHM field
│       ├── native.rs           mmap-backed native binding
│       ├── python.rs           PyO3 bindings → controller_python/monkey_shared.so
│       └── web.rs              wasm-bindgen WebSharedMemory (offsets, defaults)
├── game_node/                  Bevy game (native + WASM)
│   └── src/
│       ├── lib.rs              plugin wiring, resource registration
│       ├── main.rs             native entry
│       ├── shared_memory/
│       │   ├── shared_memory_reader.rs    SHM init, command reads, ring-buffer
│       │   ├── shared_memory_writer.rs    state writes, frame counters
│       │   └── shared_memory_web_extension.rs   WASM JS-bridge glue
│       └── utils/
│           ├── setup.rs            setup_environment + setup_round
│           ├── pyramid.rs          pyramid geometry + decoration placement
│           ├── decorations.rs      shape meshes + per-decoration rotation
│           ├── load_assets.rs      PBR texture/audio loading + check_scene_ready
│           ├── warmup.rs           sub-pixel warmup scene (pipeline pre-compile)
│           ├── handle_commands.rs  reset / animation / rotation / blank / stop
│           ├── game_functions.rs   door animation, score bar
│           ├── camera.rs           persistent camera
│           ├── ui.rs               UI scaling
│           ├── debug_functions.rs  photodiode marker, debug overlays
│           ├── objects.rs          shared components & resources
│           └── systems_logic.rs    plugin schedule wiring (Startup through Last)
├── controller_python/
│   ├── controller.py           native controller (FSM driving the experiment)
│   ├── monitor.py              live SHM monitor (prints g_dt / r_dt / gaps)
│   └── monkey_shared.so        built from `shared` with --features python
├── controller_main.js          web controller source (mirrors controller.py);
│                               minified into deploy_frontend/ by terser
├── deploy_frontend/            served web bundle (see §19)
│   ├── index.html              landing page (role-rendered; loads WASM)
│   ├── login.html              password page
│   ├── controller_main.min.js  minified build output of controller_main.js
│   ├── polar_hr.js             optional heart rate band (Polar H9, see §20)
│   ├── game_node -> ../game_node      symlink (WASM build dir is game_node/pkg)
│   ├── assets -> ../game_node/assets  symlink
│   └── trials_config -> ../trials_config  symlink
├── trials_config/
│   └── trial_editor.html       browser-based trial JSON editor
├── tools/
│   ├── verify_trial_logs.py    drift / gap / FPS verifier + session overview (native + web ZIPs)
│   └── tests/test_polar_hr.js  `node` tests for the heart rate band library (§20)
└── assets/                     PBR textures (color, normal, mr, occlusion, depth)
```

---

## 2. Build & Run

### Native game
```
cargo build --release -p game_node
./target/release/game_node
```

### Shared library for Python controller
```
cargo build --release -p shared --features python
cp target/release/libshared.so controller_python/monkey_shared.so
```

### Controller (native)
```
python controller_python/controller.py <trials_config.json>
python controller_python/monitor.py --hz 60      # live SHM dashboard
```

### WASM build
```
wasm-pack build game_node --target web --release --out-dir pkg
gzip -9 -k -f game_node/pkg/game_node_bg.wasm
npx terser controller_main.js -c drop_console=true,drop_debugger=true -m \
  -o deploy_frontend/controller_main.min.js
```
Output lands in `game_node/pkg`, reached through the `deploy_frontend/game_node`
symlink. Serve `deploy_frontend/` over HTTP with COOP/COEP headers (see §6,
§19). The page
needs `Cross-Origin-Opener-Policy: same-origin` and
`Cross-Origin-Embedder-Policy: require-corp` for `SharedArrayBuffer`.

### Verifier
```
python tools/verify_trial_logs.py path/to/session.zip
python tools/verify_trial_logs.py path/to/native_logs/
```
Accepts zips, directories, and individual JSONs; auto-detects web vs.
native. Emits per-trial PNGs, a `session_overview.png` (or one per
platform when comparing native + wasm), and `summary.txt`.

---

## 3. Shared Memory Contract

`shared/src/lib.rs` defines `SharedMemory`, which is `repr(C)` with all
fields as atomics. It has three sub-structs:

- `game_structure_game` (`SharedGameState`) — written by the game,
  read by the controller. Snapshot of the latest state.
- `game_structure_control` (`SharedGameState`) — written by the controller
  to push the next trial config; read by the game on reset.
- `frame_ring_buffer` — 8-slot ring of full `SharedGameState` entries. A
  state is pushed only after the render world reports the matching wgpu
  `present()` call, so the controller can drain completed submissions it
  missed between polls. Overflow at >8 completed entries behind is detectable.

Fields are encoded as `AtomicU32`/`AtomicU64`/`AtomicBool`; floats are
stored as `f32::to_bits()` and re-read with `f32::from_bits()`.

### Notable fields
| Field | Owner | Notes |
|---|---|---|
| `frame_number` | game (`PostUpdate`) | Monotonic main-loop tick. It continues while `stop_rendering`; controllers rebase it to zero per logged trial. |
| `elapsed_secs` | game (`PostUpdate`) | Round/gameplay time accumulated from `time.delta()`. Pauses while `stop_rendering`; reset to zero for a round. |
| `render_frame_number` | game (`Last`→render world) | Monotonic ID assigned to the finished state snapshot extracted with a render submission. Controllers rebase it per logged trial. |
| `render_elapsed_secs` | game (`Last`) | Round clock sampled into the exact state snapshot carrying `render_frame_number`. |
| `present_elapsed_secs` | render world→game (`Render`→`First`) | Monotonic seconds since Bevy startup, captured immediately after Bevy calls wgpu `SurfaceTexture::present()` and paired back to the exact snapshot by `render_frame_number`. It is a portable software submission/presentation marker, **not measured photon onset**: compositor queueing and scanout remain. |
| `photodiode_white` | game (`Last`) | Final visible+white state of the calibration square for the snapshot carrying the same render ID. |
| `is_animating` | game | Set during door animation; verifier uses this to exclude pauses from drift. |
| `is_rendering_stopped` | game | Mirror of `GameConditions.stop_rendering`. |
| `is_scene_ready` | game | Set true once textures + warmup complete. |
| `is_blank` | game | True while `BlankScreen` entity exists. |
| `decorations_rotation` | controller | `[i32; 3]` per face; `-1` = random (seeded), else degrees. |
| `camera_rotation_sense` | controller | `i32 ∈ {-1, +1}`; multiplies rotation speed. |
| `target_door` | controller | Index of the door to align to. |
| `colors`, `decorations_color` | controller | Per-face `[r,g,b,a]` color masks; `a` is mask strength, not transparency. `0` keeps the texture color and `1` applies RGB fully. |
| Door / pyramid / texture indices | controller | See `shared/src/lib.rs:153+`. |
| `session_time_left` | controller | f32 bits, `1.0` = full session left, `<0` hides the clock. Live-synced. |
| `correct_streak` | controller | Session-wide correct/wrong balance (correct +1, wrong −1, floor 0). Persists across levels and drives ambient particle density. Live-synced. |
| `platform_texture`, `background_texture` | controller | `Texture` enum index for the ground plane / curved wall. Per-level. |
| `platform_color_mask`, `background_color_mask` | controller | `[f32; 4]` = `[r, g, b, a]`; `a` is mask strength, `0` = the bare texture. Per-level. |

`READ_ONLY_FIELDS` (`shared/src/lib.rs`) lists fields the controller must
not write — render-side timestamps, photodiode state.

### Decoration shapes
`DecorationShape` enum (`shared/src/lib.rs:85`) is **append-only**:
`Triangle, Square, Circle, Diamond, Star, Cross, Rectangle, Oval,
Pentagon, Kite, Rhombus, Trapezoid, Semicircle`. All meshes are built via
`fan_mesh` in `game_node/src/utils/decorations.rs`. Per-decoration random
rotations are seeded with `GRID_RANDOM_ROTATION_SEED = 0xDEC0_DEAD`
(`ChaCha8Rng`).

---

## 4. Game-Side Architecture (Bevy)

### Plugins
- `SystemsLogicPlugin` (`game_node/src/utils/systems_logic.rs`) wires
  every game system.
- `StateEmitterPlugin` (`game_node/src/shared_memory/shared_memory_writer.rs`)
  registers the counters, state queue, render-world ID extraction, and
  presentation-completion channel.

### Schedules
```
Startup:        init_shared_memory_system
                spawn_persistent_camera
                setup_environment
                spawn_score_bar_pool         (level chain, top-center — see §14e)
                spawn_left_score_bar         (trial bar, bottom — see §14e)
                spawn_session_clock          (round clock, blank screen only)
                setup_ambient_motes          (ambient particle pool)

Update (once):  wait for SharedTextureManifest
                preload_required_textures
                spawn_warmup_scene

PreUpdate:      read_shared_memory_commands       (chained)
                read_shared_memory_game_state_local  (seq-gated, snapshot copy)
                sync_live_state_from_shm           (every-frame copy of
                                                    progress_bar_*, score_bar_*,
                                                    session_time_left,
                                                    correct_streak, shake_*)

First:          commit_render_sample         (drains render-world markers;
                                              stamps and ring-pushes each
                                              exact matching snapshot)

Update:         update_ui_scale
                tick_warmup
                check_scene_ready
                flash_photodiode             (DebugFunctionsPlugin)
                handle_reset_command         (chained)
                handle_check_alignment
                handle_blank_screen
                handle_stop_rendering
                handle_rotation
                handle_zoom
                update_faint_aligned_door    (always-on white hint on aligned door)
                handle_animation_door_command
                handle_door_animation
                update_winning_face_glow     (lights winning pyramid face during win)
                handle_camera_shake          (after handle_zoom — uses base position)
                update_score_bar             (level chain dots + connectors)
                update_left_score_bar        (color-interp trial bar)
                update_session_clock         (conic sweep; blank screen only)
                update_fog, update_fireflies (win-time swarm)
                update_ambient_motes         (streak-driven ambient swarm)

PostUpdate:     clear_pending_commands       (chained)
                increment_timing             (counter always ticks;
                                              elapsed clock can pause)
                update_shared_memory_local
                write_shared_memory_game_state (latest live atomics only)

Last:           stage_render_sample          (finished state + final
                                              photodiode value + render ID)

Render world:   render_system / wgpu present
                mark_frame_presented         (same extracted render ID)
```

> **Single vsync schedule.** Every system above runs at the display
> refresh rate (one tick per rendered frame). There is no `FixedUpdate`
> in this app — see §8 for the consolidated clock model and §14c for
> the migration log. `WinitSettings::continuous()` keeps the `Update`
> schedule firing each vsync even without input.

### Why ID pairing matters

wgpu exposes a call that schedules a swapchain image for presentation; it
does not expose a portable timestamp for compositor latch, scanout, or
photon onset. The most defensible software measurement in this stack is
therefore an `Instant::now()` immediately after `SurfaceTexture::present()`.
The photodiode is the independent measurement of physical onset.

The old implementation stamped the previous frame at the next main-world
`First`. That relied on assumed back-pressure and could pair a timestamp
with mid-`Update` or next-frame state, especially with native pipelined
rendering. The current implementation pairs explicitly by ID:

The implementation:

1. **`stage_render_sample`** runs in `Last` for main-world frame *N*. It
   increments a process-wide render ID, copies the finished
   `SharedGameStateLocal`, and samples the final photodiode color. The ID is
   extracted with the render world.
2. Bevy's render system submits the frame and calls wgpu `present()`.
   **`mark_frame_presented`** immediately records `(ID, Instant)` using the
   same Rust path on native and WASM.
3. **`commit_render_sample`** drains completions in a later main-world
   `First`, finds the snapshot with that exact ID, fills the existing
   `present_elapsed_secs`, and pushes that snapshot to the ring. It never
   combines kinematics from one ID with timing from another.

The delay from this marker to light emission is not assumed constant by the
software. Calibrate/validate it with the alternating square and photodiode.
Relevant API semantics: wgpu's `present()` schedules the surface texture for
presentation; browser animation-frame timestamps describe callback/rendering
timelines rather than physical scanout.

Timing references: [wgpu `SurfaceTexture::present()`](https://docs.rs/wgpu/latest/wgpu/struct.SurfaceTexture.html),
[wgpu FIFO queue semantics](https://docs.rs/wgpu-types/latest/wgpu_types/enum.PresentMode.html),
[MDN `Event.timeStamp`](https://developer.mozilla.org/en-US/docs/Web/API/Event/timeStamp),
[MDN `performance.timeOrigin`](https://developer.mozilla.org/en-US/docs/Web/API/Performance/timeOrigin),
[Linux evdev timestamps](https://kernel.org/doc/html/latest/input/input.html), and
[Linux `EVIOCSCLOCKID`](https://github.com/torvalds/linux/blob/master/include/uapi/linux/input.h).

### Frame counters and round_start lifecycle

| Counter | Where it ticks | Pauses on `stop_rendering`? | Resets on `handle_reset_command`? |
|---|---|---|---|
| `FrameCounterResource` (`frame_number`) | `PostUpdate::increment_timing` | No (increment precedes early return) | No |
| `RenderFrameCounterResource` (`render_frame_number`) | `Last::stage_render_sample` | No | No |
| `RoundStartTimestamp` (→ `elapsed_secs`) | `PostUpdate::increment_timing` (accumulates `time.delta()`) | Yes | Reset to `Some(Duration::ZERO)` in `setup_round` |

Both counters are raw process-wide IDs. The controllers record a per-trial
zero and export rebased values, while `elapsed_secs` begins near zero for the
round. Warmup uses the monotonic render counter.

### Warmup scene
`game_node/src/utils/warmup.rs` spawns a sub-pixel (scale 0.001) scene
containing one instance of every `StandardMaterial` variant the game can
use, plus a representative mesh, at startup. This forces texture upload
+ pipeline compilation before trial 0 begins, eliminating the
~1.3 s stall that used to appear at the first PLAYING state.
`tick_warmup` despawns these entities once
`WARMUP_FRAMES_AFTER_LOAD = 20` frames have passed after every texture
is fully loaded, then sets `WarmupState.complete = true`.
`check_scene_ready` (`load_textures.rs`) gates `is_scene_ready` on both
`all_loaded` AND `WarmupState.complete`.

---

## 5. Controller FSM

Both `controller_python/controller.py` and `controller_main.js`
implement the same state machine:

```
INIT → WAITING_FOR_START → PLAYING → ANIMATION_DOOR → COOLDOWN → INIT (next trial)
                                  ↘ TIMEOUT_ANIMATION ↗
```

Key invariants and recent fixes:

- **R-press during WAITING_FOR_START does NOT issue `reset`.** It only
  flips `stop_rendering=false`. Reset already happened in `handle_init`.
  (Previously issuing reset again caused a full pyramid despawn/respawn
  burst on every trial start, ~1.3 s GC pause.)
- **Frame-tracking re-sync** at the end of `handle_init`:
  - Python: `self.current_frame = -1; self.last_write_head = self.shm_wrapper.frame_write_head()`
  - JS: `currentFrame = -1; lastWriteHead = readU64(headView, 0)`
- **`logFrame` keys by `state.frame_number`**, not the controller's
  local `currentFrame`. Keying by the latter caused intermediate ticks
  to overwrite each other and produced fake "gaps" in the verifier.
- **Intermediate-frame logging** is gated on the FSM being in
  `PLAYING` / animation states. Logging in `WAITING_FOR_START` produced
  the "two timelines" artefact in plots because frames from a stale
  trial mixed with the new one.

### Logging schema
Per-trial JSON containing one entry per game frame seen by the
controller. Fields include `frame_number`, `render_frame_number`,
`present_elapsed_secs`, `photodiode_white`, `is_animating`, plus
state copies of the control fields. Each row also has `commands_sent` and
nullable `check_input_event_elapsed_secs`; the latter is populated only on
the dispatch row for a human space/tap check and uses the controller's
monotonic clock. `session_info.app_start_unix_ns` maps that controller-clock
zero to Unix time. In the web controller the zero is taken right before
`wasm_main()`, so these times compare directly with `present_elapsed_secs`
(§20); in `controller.py` it is the controller process start. It is deliberately controller metadata, not a new SHM
state field. `elapsed_secs` / `render_elapsed_secs` remain SHM-only.

---

## 6. Trial Editor (`trials_config/trial_editor.html`)

Browser editor for trial JSONs. Notes:

- `defaultObject` includes `decorations_rotation: [0, 0, 0]` and the
  `_type` field is **preserved on export** (previously stripped, which
  caused custom objects with door indices 2 or 5 to be reclassified on
  reload).
- Imports backfill `decorations_rotation` and `camera_rotation_sense`
  via an `Array.isArray` check so old trial files still load.
- Per-face rotation widget supports a "Rand" toggle (sets the value to
  `-1`) and a degrees input. `applyRotation` propagates the value to
  any face that shares a constraint group.
- `camera_rotation_sense` is a fixed-group `<select>` with `+1`/`-1`.
- A **Background** section sits between Objects and Trials: texture dropdown +
  colour-mask picker (its alpha input is the mask strength) for the platform
  and the background. `enforceLevel` backfills all four keys on import.
- The toolbar shows the name of the file being edited. The editor loads the
  trial selected in the admin menu (this tab's `sessionStorage`) if there is
  one, else the server default — the same precedence the game uses.

---

## 7. System Architecture Overview

```
┌─────────────────────────┐       ┌───────────────────────────┐
│       Controller        │       │        Game (Bevy)        │
│  (Python native / JS)   │       │                           │
│                         │       │  PreUpdate (vsync)        │
│  Writes commands ──────────────▶│    read commands          │
│                         │       │                           │
│                         │       │  Update (vsync)           │
│                         │       │    game logic, rotation,  │
│                         │       │    animation, rendering   │
│                         │       │                           │
│                         │  SHM  │  First                    │
│  Reads completed  ◀─────────────│    ID-match completion    │
│  state + logs           │       │    + ring push            │
│                         │       │                           │
│                         │       │  PostUpdate (vsync)       │
│                         │       │    elapsed_secs+=delta    │
│                         │       │    frame_number++         │
│                         │       │    write latest live SHM  │
│                         │       │                           │
│                         │       │  Last: snapshot + ID      │
│                         │       │  Render: present + marker │
└─────────────────────────┘       └───────────────────────────┘
                                           │
                                    GPU pipeline → Compositor → Scanout → Photons
```

---

## 8. Single Clock Domain (vsync)

All game systems — command handling, gameplay logic, animations, score
bar updates, SHM writes — run **once per rendered frame** in Bevy's
standard `PreUpdate` / `Update` / `PostUpdate` schedules. There is no
`FixedUpdate` schedule in this app; `Time::<Fixed>` is not inserted as a
resource. The fixed/render split that earlier versions of this document
described has been removed.

| Field                  | Where written                  | Pauses on `stop_rendering`? |
|------------------------|--------------------------------|-----------------------------|
| `frame_number`         | `PostUpdate::increment_timing` | No                          |
| `elapsed_secs`         | `PostUpdate::increment_timing` | **Yes**                     |
| `render_frame_number`  | `Last::stage_render_sample`    | No                          |
| `render_elapsed_secs`  | `Last::stage_render_sample`    | Follows paused round clock  |
| `present_elapsed_secs` | render marker + `First` commit | No                          |
| `photodiode_white`     | `Last::stage_render_sample`    | No                          |

Both counters normally advance once per main/render iteration and remain
monotonic across resets. They are identifiers, not proof that every display
refresh was delivered. `elapsed_secs` is the pause-aware gameplay clock.
Both counter fields remain in SHM/logs for compatibility and are rebased by
the controllers per trial.

### Refresh-rate independence
Because the loop is vsync-driven, the per-tick cadence equals the
display refresh rate (60 Hz / 120 Hz / 144 Hz / VRR). Anything that
should be wall-clock-stable across displays must multiply by
`time.delta_secs()`. As of this writing:

- **Door animations** use `time.elapsed()` ✓
- **`elapsed_secs` accumulation** uses `time.delta()` ✓
- **Camera rotation / zoom** use `movement_scale =
  clamp(delta / (1/60), 0, 2)` in `shared_memory_reader.rs` ✓. This preserves
  the configured 60-Hz feel, compensates up to two missed frame intervals,
  and caps a long freeze so the object cannot jump arbitrarily far.

### Refresh rate: OS-reported vs measured
The hardcoded `REFRESH_RATE_HZ` constant has been removed. Both
controllers now record two independent values per session:

- **`session_info.refresh_rate_hz`** — queried directly from the OS /
  browser at startup. Native: `xrandr --current` parsed in
  `_query_display_refresh_rate_hz()` (works on X11 and XWayland;
  returns `None` if `xrandr` is missing or the output doesn't parse).
  Web: `screen.refreshRate` (Chrome 121+; `null` elsewhere — no
  fallback).
- **`timing_health.refresh_rate_hz_measured`** — `1 /
  median(Δpresent_elapsed_secs)`. Deltas are formed inside each trial and
  then pooled; no synthetic interval crosses a reset boundary.

Existing summary keys are preserved: `render_gaps` now counts within-trial
intervals above `1.5 × trial median`; `freeze_events` counts runs of intervals
above `3 × trial median`; and `drift_max_s` is the maximum absolute departure
from each trial's median-cadence timeline. Mean/std are still reported for
distribution description. Lag-1 Δt autocorrelation is derived in the analysis
notebook rather than expanding the production log schema.

The two should agree to <0.5 Hz on a healthy Fifo session.

---

## 9. Latency Pipeline (game state → photon)

```
 Game logic      Render submit    GPU work         Compositor       Scanout
 (Update)        (end of Update)  (GPU pipeline)   (OS/browser)     (LCD/OLED)
     │               │                 │                 │              │
     ├ <1 ms ──────▶ ├ <1 ms ──────▶  ├ 0.5–8 ms ──▶   ├ 0–16.7 ms ─▶ │
```

| Stage | Typical | Worst |
|---|---|---|
| Game logic → render submit | <1 ms | <1 ms |
| CPU render submission | <1 ms | <1 ms |
| GPU pipeline | 0.5–3 ms | 8 ms |
| Compositor (Fifo) | 0–16.7 ms | 33.4 ms |
| Display scanout (top) | ~0.1 ms | ~0.5 ms |
| **Total** | **~1–20 ms** | **~45 ms** |

Do not assume this latency is constant: compositor depth, VRR, scanout,
browser scheduling, and thermal throttling can change it. The photodiode
measures actual light onset and lets the software marker's offset and
variability be estimated.

---

## 10. Photodiode Calibration

### Setup
1. Place the photodiode on the top-left corner over the 50×50 px square.
2. Connect to DAQ / scope with ≤0.1 ms resolution.
3. Press **B** in the game to enable the calibration square.

### Protocol
1. Let it run several seconds; the square alternates W/B every render frame.
2. Record sensor transitions `T_sensor[i]` and the matched logged
   `present_elapsed_secs[i]` + `photodiode_white[i]`.
3. Align W→B transitions: `T_offset = T_sensor − T_game`.
4. Verify `T_offset` is stable (±0.5 ms across ≥100 transitions).

### Applying
`T_display = present_elapsed_secs + T_offset` after mapping the DAQ and game
clocks into the same time domain. For critical analyses, the DAQ transition
itself is the authoritative onset; this equation is a calibrated estimate.

### Expected values
| Setup | Typical T_offset |
|---|---|
| Native Linux, simple compositor, LCD | 16–25 ms |
| Native Linux, OLED | 8–18 ms |
| Native Windows (DWM) | 25–40 ms |
| WASM in Chromium | 20–35 ms |

---

## 11. Native vs WASM

| Aspect | Native (Linux) | WASM (browser) |
|---|---|---|
| Update loop driver | OS compositor vsync | `requestAnimationFrame` |
| Clock precision | `Instant::now()` ~ns | `performance.now()` ~5–100 μs† |
| Vsync reliability | High | Browser may throttle |
| Dropped frames observable | Yes | Yes (rAF may skip silently) |
| GC / JIT pauses | None | Rare >1 ms spikes |
| Thread model | Game + controller separate processes | Same thread, rAF-interleaved |

† Browsers degrade `performance.now()` to ~100 μs unless served with:
```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

**Recommendation**: native for timing-critical sessions. WASM is fine
for piloting/training.

### Web controller loop
Driven by `requestAnimationFrame` (not `setInterval`). Polling every
1 ms via `setInterval` was preempting the render loop and producing
~30–45 fps in the game. rAF aligns controller polling with vsync and
restores stable 60 Hz.

---

## 12. Ring Buffer & Polling

- 8-slot ring of full `SharedGameState`. Game pushes one entry per
  render-world completion (`First::commit_render_sample`), after matching
  the completion ID to its finished `Last` snapshot.
  Controller drains via `read_game_state_since()`.
- Overflow detectable: `current_head - last_head > 8`.
- **Snapshot read** (`read_game_state`) gives the latest fields; the
  ring is the only way to recover frames the controller polled past.

What the monitor cannot capture: actual display onset (photodiode only),
whether the compositor displayed every submitted image, scanout position, or
sub-frame optical timing.

---

## 13. Drift Sources & Definition

In trial logs you will see "drift" — the gap between game time and wall
clock. Since the migration to a single vsync-driven schedule (§4, §8),
`elapsed_secs` is just `time.delta()` accumulated per rendered frame, so
the drift definition is simpler than it used to be. Remaining causes:

1. **Intentional pauses** (`stop_rendering`, door animations) where
   `elapsed_secs` is paused by design but the monotonic frame counters and
   controller wall-clock keeps ticking. The verifier excludes these via
   the `is_animating` flag — see
   `tools/verify_trial_logs.py::_active_drift_series()`.
2. **Display ≠ 60 Hz** on 120 Hz / VRR displays. The game ticks at the
   display refresh rate, so `frame_number / 60` is no longer a faithful
   wall-clock proxy. The measured rate is now reported in
   `timing_health.refresh_rate_hz_measured`; divide by that instead.
3. **Frame-logging key mismatch** (fixed): keying log by local
   `currentFrame` instead of `state.frame_number` caused intermediate
   ticks to overwrite and produced fake gaps. Both controllers now key
   by `state.frame_number`.

"Active drift" in plots = `elapsed_secs − Σ(non-animating Δpresent_elapsed_secs)`.

---

## 14. Recent Changes (this session)

- **Trial-log schema slimmed**: `elapsed_secs` and `render_elapsed_secs` are
  no longer recorded per frame. Both remain in SHM (the FSM still reads
  `elapsed_secs` for trial-timeout). Analysis is indexed on
  `present_elapsed_secs`; verifier falls back to `elapsed_secs` for legacy logs.


- **New decoration shapes** (append-only enum): Rectangle, Oval,
  Pentagon, Kite, Rhombus, Trapezoid, Semicircle. Meshes via `fan_mesh`
  in `game_node/src/utils/decorations.rs`.
- **Per-decoration rotation**: `decorations_rotation: [i32; 3]` in SHM
  (`-1` = seeded random with `0xDEC0_DEAD`, else degrees). Applied as
  `face_rotation * Quat::from_rotation_z(decoration.rotation)`.
- **`camera_rotation_sense: i32 ∈ {-1, +1}`** SHM field; multiplies
  `speed_rotate` in `handle_rotation`.
- **Trial editor `_type` bug**: stopped stripping `_type` on export;
  `Array.isArray` backfill on import.
- **`logFrame` keyed by `state.frame_number`** in both controllers.
- **R-press no longer issues `reset`** during `WAITING_FOR_START`. Only
  toggles `stop_rendering`. Fixes the ~1.3 s trial-0 stall.
- **Warmup scene** (`game_node/src/utils/warmup.rs`) pre-compiles GPU
  pipelines + uploads textures during Startup. `check_scene_ready` is
  now gated on `WarmupState.complete`.
- **Counter semantics corrected.** `frame_number` and
  `render_frame_number` are process-wide monotonic IDs and are only rebased
  in exported trials. Only `elapsed_secs` pauses on `stop_rendering`.
- **Render-state/timing pairing.** `Last` captures a complete state plus
  photodiode value and ID; the render world marks the same ID immediately
  after wgpu `present()`; `First` commits the matched row to the ring.
- **Timing-health summaries corrected without changing keys.** Intervals are
  per-trial, refresh uses the median, and gap/freeze/drift fields are real.
- **Human check timestamp added outside SHM.** The nullable
  `check_input_event_elapsed_secs` sits beside `commands_sent`; web uses the
  DOM event timestamp and native requests `CLOCK_MONOTONIC` from evdev with
  `EVIOCSCLOCKID`.
- **Web controller**: replaced `setInterval(1ms)` with `rAF` loop.
- **Web logs**: download as ZIP grouped by level, session name from
  landing page, JSZip vendored at `vendor/jszip.min.js` (CDN+SRI failed).
- **Intermediate-frame logging gated on PLAYING / animation FSM
  states**; frame-tracking re-synced after reset in both controllers.
- **Verifier**: handles `.zip`, recursive dirs, auto-detects web;
  drift labeled "Active-time drift (animation pauses excluded)".
- **Session overview merged into `verify_trial_logs.py`**: emits
  `session_overview.png` (5-panel: outcomes, attempts, durations,
  alignment trajectory, per-trial present-Δt mean+p95) alongside the
  per-trial PNGs. Standalone `visualize_web_log.py` removed.
- **1% / 0.1% low FPS metrics**: added to the per-trial summary table,
  per-platform aggregate, and cross-platform comparison. Visualized in
  the presentation-Δt histogram (plot 5) as orange/red vertical lines.

---

## 14b. Subsequent Changes (post-2026-05-12, undocumented prior to this pass)

### Build / deployment
- **Gzipped WASM shipped**. `game_node/pkg/game_node_bg.wasm.gz` is the
  artefact loaded in production; `controller_main.js::start()` and the trial
  editor bootstrap fetch the `.wasm.gz` URL and decompress it in-browser via
  `new Response(blob.stream().pipeThrough(new DecompressionStream("gzip")))`.
  Reason: GitHub Pages does not gzip `.wasm` responses, so we
  pre-compress and inflate client-side. Build step:
  `gzip -9 -k -f game_node/pkg/game_node_bg.wasm`.
- **WebGPU feature enabled** in `game_node/Cargo.toml`
  (Bevy features: `pbr_specular_textures, webgpu, jpeg`). Browsers
  without WebGPU still fall back to WebGL2 inside wgpu.
- **Minified controller**. `controller_main.min.js` is the served file;
  produced by
  `npx terser controller_main.js -c drop_console=true,drop_debugger=true -m`.
  `game.html` loads `./controller_main.min.js` (no `?v=` query).
- **Page title** changed in `index.html` from "Monkey 3D Game" /
  "Monkey 3D" → "3D Stimulus Game".

### Input handling (web)
- **Touch from WAITING_FOR_START starts the trial.** `touchstart`
  branch sets `_start = true` when `fsmState === FSM.WAITING_FOR_START`,
  mirroring the keyboard "R" path (PR #1, copilot fix).
- **Touch listeners ignore non-canvas / popup targets.** All three
  (`touchstart` / `touchmove` / `touchend`) early-return when
  `e.target.tagName !== "CANVAS"` and skip events inside
  `#download-popup`. Stops the download-popup buttons from being
  swallowed by `preventDefault`.

### Download / logs (web)
- **Auto-download on level finish.** `showDownloadPopup()` now calls
  `downloadLogs()` immediately, so the ZIP is offered without the user
  pressing the button. The button remains as a manual fallback.
- **iOS / Safari download path explored, then reverted.** Several
  commits tried `navigator.share({ files })`, `window.open(url)`, and
  `document.body.appendChild(a)` to work around iOS WebKit's broken
  `<a download>` for blob URLs. Final state (commit 952ac9a → 6c918d8):
  back to a minimal `Object.assign(document.createElement("a"), { href,
  download }).click()` — works once auto-download is fired from a user
  gesture (`touchend` → `showDownloadPopup` → `downloadLogs`).

### Game (Rust)
- **`handle_door_animation` respects `intensity_factor`.** The emissive
  colour is now scaled per-channel by `intensity_factor` (was hard-coded
  to `color.to_linear()`). Fix for "green light not visible on win" on
  some hardware (commit bfb6fb7 prerequisite).
- **Pyramid spotlights: `shadows_enabled = false`** in
  `spawn_pyramid_base` (`pyramid.rs`). Perf — shadow maps cost more than
  the visual gain. The main environment spotlight is intentionally separate:
  it casts shadows natively but disables them on WASM through
  `lighting_constants::SHADOWS_ENABLED`.
- **Update ordering:** `handle_check_alignment` runs just after reset;
  `handle_animation_door_command` runs immediately **before**
  `handle_door_animation`, so a newly received command initializes animation
  state and the animation system can consume it in the same tick.
- **Reset drains cue state:** active sound entities are despawned and
  `animation_start_time`, `animate_all`, and `phase_sound_played` are cleared.
  The hint cue now loads the intended `hint_sound.ogg` rather than the longer
  `audio_earthquake.ogg`.

### Controller logic
- **Single-green branch no longer gated on `nrAttempts < suggestionThreshold`**
  in both `controller_main.js` and `controller_python/controller.py`.
  Previously a correct alignment past the suggestion threshold did not
  trigger the green light (`bfb6fb7`). Now: `in_win_budget AND
  cosine > threshold` ⇒ single green, regardless of attempt count.

### Trial-log schema (controller, both platforms)
- **`elapsed_time` → `elapsed_time_no_anim` + `elapsed_time_anim`.**
  Per-trial durations are bucketed by the preceding frame's
  `is_animating` flag, summed over `present_elapsed_secs` deltas.
  Verifier and per-trial PNG titles report both. Old `elapsed_time`
  is removed (legacy logs still work via the verifier's fallbacks).
- **Per-trial frame-number rebasing.** `frame_number` and
  `render_frame_number` in logged frames (and the `frameLog` keys) are
  zero-based per trial. `_frame_zero` / `_render_frame_zero` are
  captured on the first logged frame; raw SHM values minus the zero are
  written into the log. `win_event` now stores `win_frame_number`
  (rebased) instead of `frame_number`.
- **Level summary rename + slim**. `trials` → `trials_runs`;
  `duration_s` → `elapsed_time_no_anim` + `elapsed_time_anim` (summed
  from member runs). Removed aggregates: `outcomes`, `total_attempts`,
  `chain_idxs_end`. `level_config` no longer includes the `fixed`
  block (it duplicates the per-trial config).
- **`start_orient` is a sentinel in trial JSON** (editor and saved
  levels store `-1`); the controller randomly picks from
  `START_ORIENTS` at trial init, writes the chosen value into SHM,
  AND records it as a top-level `start_orient` field in the trial log
  and `trials_runs[]` entry. `trial_config` no longer carries
  `start_orient`. Trial editor (`trial_editor.html`) sets and force-
  rewrites `fixed.start_orient = -1` on import so old files don't look
  editable.

### Verifier (`tools/verify_trial_logs.py`)
- **Per-trial PNGs annotate animation spans** (green `axvspan`) and
  **checked-attempt markers** (red dots) on both the camera-angle and
  FPS subplots. Helps eyeball when win checks happened.
- **Output path de-doubles platform prefix.** `_strip_platform_prefix`
  drops a leading `{platform}/` from `source_rel_path` so files don't
  end up under `out/analysis/web/web/...`.
- **ZIP root descent.** If a session ZIP contains a single top-level
  directory (the common case — name matches the zip stem), the loader
  recurses into it, preventing the session name from appearing twice in
  output paths.
- **Per-trial title format** now includes
  `(no_anim=…s, anim=…s, total=…s)` and uses the short
  `level_NNN_trial_NNN_run_NNNN_object_NNN` slug.
- **Session overview** accepts an explicit `title` (no longer a
  free-form `title_suffix`) and prints aggregate no_anim/anim totals.

---

## 14c. Vsync-only schedule + measured refresh rate (this session)

- **`Time::<Fixed>` schedule removed.** All gameplay/command systems
  (`handle_reset_command`, `handle_check_alignment`, `handle_rotation`,
  `handle_zoom`, `handle_door_animation`, `handle_animation_door_command`,
  `update_score_bar`) run in `Update`. `increment_timing` /
  `clear_pending_commands` / `update_shared_memory_local` /
  `write_shared_memory_game_state` run in `PostUpdate`. `Time::<Fixed>`
  is no longer inserted as a resource in [lib.rs](game_node/src/lib.rs).
  Motivation: with FixedUpdate at 60 Hz drifting against vsync, the
  rendered transform was up to one fixed step stale relative to the
  current frame — visible as judder. Single-domain vsync eliminates it.
- **`REFRESH_RATE_HZ` constant deleted** from
  [shared/src/constants.rs](shared/src/constants.rs). Removed PyO3 export
  (`monkey_shared.REFRESH_RATE_HZ`) and wasm-bindgen export
  (`refresh_rate_hz()`). Also deleted unused `timing::frames_to_seconds`
  / `seconds_to_frames` / `WIN_BLANK_DURATION_FRAMES`.
- **Controllers query the OS/browser for refresh rate.**
  `session_info.refresh_rate_hz` is filled once at startup:
  `_query_display_refresh_rate_hz()` shells out to `xrandr --current`
  on Python; `_queryDisplayRefreshRateHz()` reads `screen.refreshRate`
  on JS. Returns `None` / `null` if the OS / browser doesn't expose it
  (no fallback to measurement). The measured value lives separately in
  `timing_health.refresh_rate_hz_measured` as a sanity check.
- **`frame_number` + `render_frame_number` both retained in SHM and trial
  logs** for downstream compatibility. Both raw counters are process-wide
  and monotonic; controllers rebase both in each trial.
- **`WinitSettings::continuous()`** in [lib.rs](game_node/src/lib.rs) keeps
  `Update` firing each vsync even without input. The former
  `force_redraw_every_frame` system was removed because changing the Bevy
  `Window` component did not request a winit redraw and only duplicated work.

---

## 14d. Trial-flow, lighting, and UX additions (this session)

This pass added a batch of features driven by the experimental design.
None of the §8 timing semantics changed.

### Trial-config schema additions
- **`fixed.start_object`** — `-1` = controller picks uniformly at random
  over chains; `>= 0` = specific chain index. Resolved by
  `_level_start_object` (Python) / `_levelStartObject` (JS) on every
  level transition (first level too). Editor exposes a select with
  `Random` plus one option per object.
- **Pseudo-random chain selection (shuffle bag).** The active chain for
  each trial is drawn from a `chain_bag` (Python: `self.chain_bag`; JS:
  `chainBag`) — a shuffled queue of chain indices for the current level.
  Each `complete_trial` pops the next index; when the bag empties it is
  refilled and reshuffled. Net effect: every (eligible) chain is visited
  exactly once before any chain can repeat, eliminating the long-tail
  starvation that the old memoryless `pr_switching_chain` reroll could
  produce. At level start the bag is built from
  `_refill_chain_bag(exclude=active_chain)` / `_refillChainBag(activeChain)`
  so the starter is not re-drawn within its own first cycle. ADVANCE
  still caps the chain position at `n` (see `_chain_pos` in §14e); finished
  chains can be re-visited but cannot advance past their terminal position; a level completes only when every
  chain hits terminal simultaneously. The old `pr_switching_chain` field
  and `_maybe_switch_chain` / `_maybeSwitch` logic are gone; legacy
  trial JSONs that still contain the key are silently ignored (the
  editor strips it on import).
- **`fixed.remove_completed_chains`** — bool, default `false`. When
  `true`, chains whose `chain_idxs[i] >= n_trials` are filtered out of
  the bag at refill time (matches the original "remove finished chains
  from the pool" behaviour). When `false` (default), completed chains
  stay in the bag and can be revisited — they just won't advance.
  Toggle in the editor under Trials.
- **`fixed.random_seed`** — int, default `-1`. Seeds every controller-
  side random draw on this level (chain-bag shuffle in
  `_refill_chain_bag` / `_refillChainBag`, random `start_object` in
  `_level_start_object` / `_levelStartObject`, and per-trial
  `start_orient` pick in `_handle_init`). `-1` = the controller draws
  a fresh u32 from system entropy at level start; any other value is
  used verbatim. Re-seeding happens once at controller startup and
  again on every level transition, so revisiting a level under
  modulo-wrap produces a bit-identical run (assuming the explicit-seed
  case). Python uses a per-instance `random.Random` (`self._rng`); JS
  uses a module-level mulberry32 (`_rand()` / `_seedRng()`) since
  `Math.random` is not seedable. **The resolved seed** (the literal int
  actually used, even in entropy mode) is stamped into each trial log
  and each `trials_runs[]` entry as `level_random_seed` so a recorded
  session can be replayed by copying the int back into the editor.
- **`fixed.score_bar_max`** — legacy JSON key now exposed as a **Show/Hide**
  selector. `0` hides the bottom trial-progress bar and `1` shows it; other
  non-zero magnitudes have no separate meaning and are normalized to `1` by
  the editor.
- **`fixed.show_progress_bar`** — *removed in §14e; the key is ignored by both
  controllers and stripped by the editor on import.* Was: bool, default `true`, hides the
  trial-progress dots column without touching chain logic. Implemented
  by gating `_progress_bar_size` / `_progressBarSize` to return `0`
  when the flag is false; the game-side dot visibility predicate
  (`dot.index < progress_bar_size` in
  [game_functions.rs::update_score_bar](game_node/src/utils/game_functions.rs))
  then hides every dot. Toggling back on resumes from the correct
  `progress_bar_cur_size` because that counter is computed from
  `chain_idxs` and was never zeroed.
- **`fixed.shake_amplitude`, `fixed.shake_duration`** — per-level camera-
  shake config. Defaults `0.5` and `1.0`. Forwarded as `f32::to_bits()`
  in the dedicated SHM fields (see below).
- **`trials[i].show_all`** — per-trial bool. Only consulted in the
  retroceed (final-wrong) branch; flips `animation_all_door=true` +
  `animation_colored=true` so the existing game logic paints **red on
  all doors** instead of red on the target. All other branches send
  the historical command tuple unchanged.
- `start_object` and `show_all` are in `CONTROLLER_META_FIELDS` in
  [shared/src/constants.rs](shared/src/constants.rs) so they're filtered
  out of `write_game_state`.
- Both controllers' `_backfill_level_defaults` /
  `backfillLevelDefaults` populate every new field on import so old
  `trials.jsonl` files keep loading.

### SHM additions
- **Commands**: `shake: AtomicBool`. Sent on every wrong-alignment
  check (`cosine < threshold`).
- **State (game_structure_control)**:
  - `score_bar_value: AtomicU32`, `score_bar_max: AtomicU32` —
    controller-owned, live-updated.
  - `shake_amplitude: AtomicU32` (f32 bits), `shake_duration: AtomicU32`
    (f32 bits) — per-level config.
- **`SCORE_BAR_DEFAULT_MAX = 0`** in
  [shared/src/constants.rs](shared/src/constants.rs) so the bottom trial bar is
  invisible before the controller writes a real max.

### Live SHM sync (was a latent bug)
`read_shared_memory_game_state_local` is gated by `command_seq`, but
`read_shared_memory_commands` runs first in PreUpdate and already
advances `last_seq.0`, so the second system always returned early —
`local_game_struct.0` was only refreshed when `handle_reset_command` →
`setup_round` ran (i.e., on trial init). This meant the score bar,
shake params, and any future controller-owned live state would only
update at trial boundaries.

Fix: new `sync_live_state_from_shm` system added to PreUpdate (third in
the chain). It bypasses the gate and copies just the live controller-
owned fields each frame:
```rust
local_game_struct.0.score_bar_value = gs.score_bar_value.load(Relaxed);
local_game_struct.0.score_bar_max   = gs.score_bar_max.load(Relaxed);
local_game_struct.0.shake_amplitude = gs.shake_amplitude.load(Relaxed);
local_game_struct.0.shake_duration  = gs.shake_duration.load(Relaxed);
```
The seq-gated full-snapshot copy is still useful for fields that only
need to refresh on trial reset; this system layers on top for the few
fields that need per-frame propagation.

### Light palette
- `LIGHT_RED = #8B0000` and `LIGHT_GREEN = #CCFF00` exposed as `Color`
  consts in [handle_commands.rs](game_node/src/utils/handle_commands.rs).
- `handle_animation_door_command` collapsed to:
  `colored && !all_door → GREEN`, else `RED`. The old four-way
  truth table (with the alpha-0 "invisible" branch) is gone.
- `update_score_bar` / left-bar share the same palette.

### Always-on aligned-door hint (`update_faint_aligned_door`)
The door most-aligned with the camera always glows a faint white. Lives
in [game_functions.rs](game_node/src/utils/game_functions.rs).
- `HoleLight` and `HoleEmissive` now carry a `door_index: usize` so
  the system can filter without joining through `ChildOf`.
- During alignment the door's emissive is set to
  `WHITE * FAINT_ALIGNED_INTENSITY_FACTOR` (default `1/8`) and the
  spotlight is set to
  `max_intensity * FAINT_ALIGNED_SPOTLIGHT_FACTOR` (default `1/64`)
  with `FAINT_ALIGNED_SPOTLIGHT_RANGE = 4.0` instead of the normal
  `HOLE_SPOTLIGHT_RANGE = 25.0`. All four constants live in
  [shared/src/constants.rs::lighting_constants](shared/src/constants.rs)
  so they're tweakable without recompiling the system body.
- When `is_animating` flips true the faint system **clears all emissives
  and spotlights**, restoring spotlight ranges to `HOLE_SPOTLIGHT_RANGE`,
  so the win/wrong animation can paint cleanly from a black baseline.
- The hole pentagon material now uses `base_color: Color::BLACK` (see
  [pyramid.rs](game_node/src/utils/pyramid.rs)) — default `WHITE` was
  picking up ambient and washing out the small emissive deltas.

### `animate_all` spotlights
`handle_door_animation` no longer forces `target_intensity = 0.0` when
`animate_all = true`. Instead spotlights run at
`max_intensity * intensity_factor * FAINT_ALIGNED_SPOTLIGHT_FACTOR`,
which matches the always-on hint's brightness. This lets the "wrong on
all doors" (`show_all=true`) path actually be visible (and dim).

### Winning face glow (`update_winning_face_glow`)
During the win animation only (color == `LIGHT_GREEN` && `!animate_all`),
the triangular pyramid face above the winning door is lit with a soft
green emissive over the same `fade_out / stay_open / fade_in` envelope
as the door spotlight.
- New `PyramidFace { normal: Vec3 }` component on each face entity
  ([pyramid.rs](game_node/src/utils/pyramid.rs)).
- At runtime the system picks the face whose world-space normal best
  matches the target door's world-space normal (both rotate by the
  shared `RotableComponent` yaw, so the dot product is stable).
- `WINNING_FACE_GLOW = 0.4` scales `LIGHT_GREEN.to_linear() *
  intensity_factor`. Other faces are forced to `LinearRgba::BLACK`.

### Camera shake (`handle_camera_shake`)
Damage-style shake on wrong attempts. Lives in
[camera.rs](game_node/src/utils/camera.rs).
- New `CameraShakeState` resource holds `start: Option<Duration>`,
  `amplitude`, `duration`.
- Triggered by SHM cmd `shake`. Amplitude/duration are read from
  `local_game_struct.0` (kept fresh by `sync_live_state_from_shm`).
- Effect: small `rotate_local_x` (pitch) + `rotate_local_z` (roll)
  jitter, exponentially decayed (`exp(-4t/duration)`), two pseudo-random
  sine frequencies (`37 Hz`, `53 Hz`).
- **Pitch and roll only** — yaw (`rotate_local_y`) feeds back into
  `handle_zoom`'s euler-yaw extraction next frame and drifts the orbit
  position; pitch/roll don't. `handle_zoom` calls `look_at(ZERO, Y)`
  each frame which resets rotation, so no accumulation.
- Controllers send `shake=true` whenever a `check` press has
  `cosine_alignment <= threshold` (same predicate that decrements the
  score bar). `shake=false` on correct.

### Bottom trial-progress bar
The component names retain their historical `LeftScoreBar*` prefix, but the
bar is centered at the **bottom** of the screen and fills left to right. It
shows the mean trial position across all objects in the current level. The
controller sends a fixed 0–1000 scale; `fixed.score_bar_max` only controls
visibility. `update_left_score_bar` hides the root when the value is `0`,
changes the fill from red to green as the level progresses, and blinks the
step being gained or lost during the door animation.

### Top level-progress row
The other progress display is centered at the **top**. It shows one circle per
level, fills them left to right as levels finish, and wraps to another row when
needed. This display is always present; the retired `show_progress_bar` key no
longer controls it.

### Editor settings
[trial_editor.html](trials_config/trial_editor.html) exposes `start_object`
(Random or an object index), a Show/Hide control backed by `score_bar_max`,
camera shake settings, and the per-trial `show_all` option. Hover text describes
the current runtime behavior and valid ranges. `enforceLevel` fills missing
fields and normalizes invalid imported values. The retired
`pr_switching_chain` and `show_progress_bar` keys are stripped on import;
`start_orient` remains a `-1` sentinel because the controller selects and logs
the real orientation for every trial.

### Controller-side housekeeping
- Both `_CMD_KEYS` lists (module-level and class-level in Python; the
  JS `CMD_DEFAULTS` and `triggers`) include `shake`.
- Python `write_no_commands` builds the dict from `_CMD_KEYS` rather
  than enumerating keys inline, so future SHM cmd additions only need
  the `_CMD_KEYS` update.
- `session_info.paradigm` is the basename of the loaded `trials.jsonl`
  (Python takes `sys.argv[1]` if provided; JS uses either
  `custom_trials_name` from sessionStorage or the default
  `trials.jsonl`).

### Rebuild order after this session
```
cargo build --release -p shared --features python
cp target/release/libshared.so controller_python/monkey_shared.so
cargo build --release -p game_node
wasm-pack build game_node --target web --release --out-dir pkg      # web only
```

---

## 14e. Progress UI, session clock, particles, backdrops, chain bookkeeping (2026-08-22)

A feature batch driven by experimental feedback. No §8 timing semantics
changed, and the **per-frame trial-log schema is untouched**
(`LOGGED_STATE_FIELDS` is the same list).

### Trial-config schema (`fixed`) — additive, old files keep working
| key | default | meaning |
|---|---|---|
| `platform_texture` | `7` (`Rock024_1K`) | ground-plane texture, `Texture` enum index |
| `platform_color_mask` | `[0,0,0,0]` | `[r,g,b,a]`; `a` = mask strength, `0` = bare texture |
| `background_texture` | `10` (`Tiles017_1K`) | curved back-wall texture |
| `background_color_mask` | `[0,0,0,0]` | same encoding |

Names are identical to the SHM fields, so they flow through
`expand_flat_trial` / `buildTrialState` with no conversion code. Both
controllers' backfills and the editor's `enforceLevel` populate them, so an
older `trials.jsonl` loads unchanged and re-saving through the editor writes
them out. `fixed.show_progress_bar` is now inert (ignored by both controllers,
stripped by the editor). `fixed.score_bar_max` kept its name but is now a
**visibility switch** (`0` hides the trial bar), not a capacity.

### SHM additions (`game_structure_control`)
- `session_time_left: u32` (f32 bits) — fraction of the session left.
- `correct_streak: u32` — session-wide correct/wrong balance; persists across levels.
- `platform_texture`, `background_texture: u32`; `platform_color_mask`,
  `background_color_mask: [u32; 4]` (f32 bits).
- `sync_live_state_from_shm` gained `progress_bar_size`,
  `progress_bar_cur_size` (without these the chain could not animate mid-trial),
  `session_time_left` and `correct_streak`.

### Game side
- **Level chain** (`spawn_score_bar_pool` / `update_score_bar`) moved to a
  horizontal row at the **top center**, one dot per level, filled left→right on
  level completion. **Trial bar** (`spawn_left_score_bar` /
  `update_left_score_bar`) moved from the left edge to the **bottom**, showing
  the mean trial position across the level's chains — full = level complete.
  Both blink + swell during the door animation, using the value the controller
  pre-pushes on the terminal attempt (`_projected_progress`), and settle at the
  end of the animation. Rates/scales in `game_constants`
  (`PROGRESS_PULSE_HZ`, `PROGRESS_PULSE_SCALE`, `TRIAL_BAR_PULSE_HZ`).
- **Session clock** (`spawn_session_clock` / `update_session_clock`,
  [ui.rs](game_node/src/utils/ui.rs)): a white-transparent disc whose spent
  wedge sweeps clockwise from noon into dark, drawn with a Bevy
  `Gradient::Conic`. Shown **only on the between-trial black screen**, top
  center. Radius: `SESSION_CLOCK_RADIUS_PX`.
- **Ambient particles** ([fog.rs](game_node/src/utils/fog.rs)): a second,
  always-on swarm (`AmbientMote`) drifting in a ring in front of the back wall,
  independent of the win-time `Firefly` burst. Pool of `AMBIENT_COUNT_MAX` is
  spawned once at startup; density is pure visibility (motes past the current
  count get scale 0), so a change costs nothing. Count follows `correct_streak`
  in `AMBIENT_STEPS` steps from `AMBIENT_COUNT_MIN` to `AMBIENT_COUNT_MAX`;
  streak 0 = no motes. Hidden while the black screen is up. All tuning lives in
  `ambient_particle_constants` — nothing per-level, nothing in the editor.
- **Backdrops** ([setup.rs](game_node/src/utils/setup.rs)): a `Backdrop`
  marker (`Platform` / `Background`) on the ground plane and the curved wall;
  `apply_backdrops`, called from `setup_round`, rewrites each material **in
  place** via `materials.get_mut` (no asset churn per trial). `mask_tint`
  multiplies the natural texture by `WHITE.lerp(rgb, a)`, so `a = 0` is
  byte-identical to the pre-feature look. Defaults + UV tiling in
  `backdrop_constants`.
- **Perf**: both particle swarms are now `NotShadowCaster` +
  `NotShadowReceiver` and use a low-poly sphere (`.mesh().uv(6, 4)`, ~36 tris
  instead of ~600); ambient motes only spawn inside `AMBIENT_ARC_DEG`, the arc
  facing the camera (the wall arc is on −Z, the camera on +Z).
- **Components consolidated**: every `#[derive(Component)]` now lives in
  [objects.rs](game_node/src/utils/objects.rs) — `Firefly`, `AmbientMote`,
  `WarmupEntity`, `PhotodiodeMarker` moved there; their modules import them.
  Resources stayed with their subsystems.

### New constant modules ([shared/src/constants.rs](shared/src/constants.rs))
- `ambient_particle_constants` — `AMBIENT_STEPS`, `AMBIENT_COUNT_MIN/MAX`,
  `AMBIENT_WALL_GAP`, `AMBIENT_INNER_RADIUS`, `AMBIENT_ARC_DEG`,
  `AMBIENT_Y_MIN/MAX`, `AMBIENT_SIZE/SPEED/GLOW/COLOR`.
- `backdrop_constants` — `PLATFORM_TEXTURE`, `BACKGROUND_TEXTURE`,
  `PLATFORM_TILE`, `BACKGROUND_TILE`, `COLOR_MASK_NONE`. The two texture
  defaults are exported to Python (`monkey_shared.PLATFORM_TEXTURE`) and to JS
  (`controller_constants()`), so neither controller nor the editor hard-codes
  an enum index.
- `game_constants` — `SESSION_CLOCK_RADIUS_PX`, `PROGRESS_PULSE_HZ`,
  `PROGRESS_PULSE_SCALE`, `TRIAL_BAR_PULSE_HZ`.

### Chain bookkeeping — position vs. logged trial index
Previously a chain that beat its last trial parked at `idx = n`, a trial that
does not exist: it was logged and named in filenames, and a later RETROCEED
erased the fact that the chain had ever been completed. Now the position is
stored **split**:

```
chain_idxs[i]        trial index, never leaves [0, n-1]  → what gets logged
chain_last_beaten[i] bool, set when the chain beat its last trial
_chain_pos(i)        = chain_idxs[i] + beaten            → 0..n, all the arithmetic
```

`_chain_pos` is used by `_level_complete`, the chain-bag refill filter,
`_level_progress_frac` and `_projected_progress`, so every completion/progress
computation sees exactly the number it saw before. `_trial_idx()` (logs,
filenames, prints) now always names a trial that exists.

`_next_pos(delta)` owns the step rule (`+1` advance, `0` stay, `-1` retroceed)
and is used **both** by `_handle_trial_index_update` and by the value
pre-pushed to the progress bar, so the animation and the real update cannot
disagree. Rule change: **a retroceed steps back from the trial actually
played**, not from the position — a chain that has beaten its last trial drops
to the trial *before* it and needs two consecutive wins to complete again
(previously it only lost the completion and replayed the same last trial).

### Trial-log schema
- **New**: `trial_chain_completed` (bool) in the per-trial log **and** in the
  `trials_runs[]` summary row, true on the run that beat the chain's last
  trial. Computed at save time (`ADVANCE && trial_index_in_chain == n-1`),
  since `save_trial_log` runs before the index update.
- `trial_index_in_chain` now always names a real trial (was `n` for a
  completed chain).
- `trial_config` picks up the four backdrop keys automatically (it is the
  flattened `fixed`).
- `level_config` drops `fixed`, so the level summary carries the backdrop under
  its own `level_config.background` key with the same four field names.
- Per-frame rows: **unchanged**.

### Controller / frontend
- **EN/DE toggle** on the name + instructions pages
  ([index.html](deploy_frontend/index.html)); English is the markup and the
  default, German comes from an `I18N_DE` table. The choice is handed to the
  game through `sessionStorage.lang`; `controller_main.js` uses it for the
  loading/instruction/press/end-popup strings. The title stays
  "Object Manipulation" in both.
- `#start-trial-overlay` now follows `state.is_blank` instead of being opaque
  for the whole break, so game-drawn UI (the clock) is visible on the web
  during breaks.
- `correct_streak` persists across level transitions. Correct answers increase
  it by one and wrong answers decrease it by one (floored at zero), so only a
  wrong answer reduces the ambient-particle density.
- **Fixed**: `setSceneConfig` must stamp the backdrop fields. `controllerLoop`
  writes the whole state every frame from a scratch object the reader never
  fills for write-only fields, so leaving them out pushed `0` (=`Bark001_1K`,
  a bark/wood look) over the real values, which the game then picked up at the
  next reset.
- **Fixed**: promoting a library trial to default (`★ default`) now clears the
  tab's `custom_trials_jsonl` selection. `loadLevels()` prefers that selection
  over the default, so without the clear, Play silently kept replaying the
  previously selected file.

### Rebuild order after this session
```
cargo build --release -p shared --features python
cp target/release/libshared.so controller_python/monkey_shared.so
cargo build --release -p game_node
wasm-pack build game_node --target web --release --out-dir pkg
gzip -9 -k -f game_node/pkg/game_node_bg.wasm
npx terser controller_main.js -c drop_console=true,drop_debugger=true -m \
  -o deploy_frontend/controller_main.min.js
```
The SHM layout **and** the PyO3 signature both changed: a stale
`monkey_shared.so` now fails on `monkey_shared.PLATFORM_TEXTURE`, and the web
bundle and the wasm must be deployed together (the JS reads its field offsets
from the wasm).

---

## 14f. ambientCG backdrop texture library (2026-08-24)

Twenty-eight ambientCG materials were downloaded as `1K-JPG` archives and
processed with `game_node/src/scripts/prepare_bevy_textures.py`. Each source
folder therefore has a `bevy_ready/` directory containing `color.png`,
`color_tintable.png`, `normal_gl.png`, `metallic_roughness.png`,
`occlusion.png`, `displacement_inv.png`, plus the editor-only 128px WebP files
`preview.webp` and `preview_tintable.webp`. `Tiles035` and `Tiles053` do not
provide an AO map; the processor generated its neutral 1x1 white fallback. To
backfill only the WebPs without rewriting existing PBR outputs, run:

```
python game_node/src/scripts/prepare_bevy_textures.py --previews-only \
  game_node/assets/textures/*
```

`Texture` indices are persisted in JSONL/SHM and remain append-only. The new
indices, in the order supplied, are:

```
13 PavingStones143_1K    14 PavingStones016_1K    15 PavingStones142_1K
16 Tiles128B_1K          17 Tiles035_1K            18 PavingStones070_1K
19 Tiles070_1K           20 PavingStones027_1K    21 PavingStones055_1K
22 Tiles053_1K           23 Tiles104_1K            24 Tiles019_1K
25 Rocks023_1K           26 Tiles120_1K            27 Tiles118_1K
28 Tiles099_1K           29 Rocks004_1K            30 PavingStones148_1K
31 Rocks022_1K           32 Rocks005_1K            33 Tiles101_1K
34 Tiles103_1K           35 Rocks008_1K            36 PavingStones072_1K
37 Tiles124_1K           38 PavingStones049_1K    39 PavingStones107_1K
40 Tiles102_1K
```

The trial editor needs no separate texture list: `editor_constants()` exposes
the Rust enum names, and the editor builds its face, decoration, platform, and
background selectors from that array. Each selector shows the resulting
material on a compact shaded three-face cube and updates it immediately:
faces/decorations preview `preview_tintable.webp` multiplied by their selected
color mask, while backdrops preview `preview.webp` multiplied by the same
alpha-weighted mask value used by Bevy. For all three material types, alpha is
mask strength rather than surface transparency: `0` keeps the texture's source
color and `1` applies the selected RGB fully. The complete 44-material preview
pair is about 0.35 MiB instead of 140.67 MiB for the corresponding full color
PNGs.

Below the per-level Background controls, the editor also composes those same
preview maps into lightweight CSS 3D scenes, one window per object. Each is
labelled **Approximate preview** and shows three square material faces with an
opaque triangular `Metal061B_1K` lid on a regular six-sided `Wood035_1K` base,
over the configured platform and background. The lid and base use the same
relative radii, orientation, and shared center as the game geometry. A glowing
pentagonal reward marker sits on the configured `target_door` side of the base
and rotates with the object, using the game's six-door angular mapping. Scene
textures repeat instead of being stretched. The model rotates
automatically; pointer/touch dragging changes its view, while double-clicking
(or pressing Enter/Space when focused) pauses or resumes it. Its faces include
a compact sample of the configured decoration material, color, shape, count,
size, and rotation. Decoration seed `0` uses a balanced square grid; non-zero
seeds generate a deterministic, evenly dispersed random layout, and random
rotation is applied separately to every mark. Selecting another level rebuilds
the windows from that level, and material/color/decoration edits refresh them
immediately. Material edits update the existing face elements in place, so
they preserve the current drag angle and do not restart the rotating object or
its texture requests. The triangular lid and wooden base share the prism's top
and bottom planes, respectively. This is an editor approximation rather than a
Bevy render, so it adds no 3D-library or full-resolution texture download;
reduced-motion browser settings stop the automatic rotation.

Texture controls use an editor-owned floating picker rather than the browser's
native `<select>` popup. Opening it and hovering or keyboard-focusing a material
shows a larger composited preview before selection. Changes to face or
decoration mask strength are reflected while the picker is open; only that
lightweight WebP is requested.

Texture files are not embedded in `game_node_bg.wasm`. On web builds the Bevy
asset root is `game_node/assets`, so they are separate HTTP requests. After
parsing every level in the selected JSONL, both controllers collect each face,
decoration, platform, and background texture index. JavaScript and Python then
call the same `SharedMemoryWrapper`/`WebSharedMemory` method,
`publish_texture_manifest(...)`, which writes a fixed-size bitset into
`SharedMemory`. The game waits for that manifest before starting asset preload,
whether it is running as WASM or as a native executable.

`preload_required_textures` and the warmup scene touch only the published set
plus the two structural materials used independently of trial configuration
(`Wood035_1K` for the base and `Metal061B_1K` for the top). Invalid indices
still resolve to the existing `WoodFloor057_1K` fallback. This collection is
session-wide, not just for the first level, so later resets cannot encounter an
unloaded configured material. Native and web therefore use the same texture
index mapping and selection rule; the only difference is that native reads the
selected files from disk while web requests them from the server.

Both environments initially use untextured placeholder backdrop materials;
the first reset applies the configured platform/background maps. This avoids
loading the old default backdrop textures when the JSONL selected different
ones. The original downloaded maps, source preview images, `.blend`, `.usdc`,
etc. are not stored in the repository at all: `prepare_bevy_textures.py`
consumes them out of a scratch directory and only its `bevy_ready/` output is
committed, so nothing outside that folder can be served. The trial editor is
separate: opening it requests the lightweight WebP for each distinct texture
currently displayed.

---

## 14g. Low-regularity ground/snow/ice textures (2026-08-25)

Nineteen further ambientCG materials were added at indices 41-59, chosen for
having less periodic structure than the paving/tile sets, so the backdrop
interferes less with the object under discrimination:

```
41 Ground031_1K   42 Ground109_1K   43 Ice002_1K      44 Snow012_1K
45 Ground049C_1K  46 Snow008B_1K    47 Ground035_1K   48 Snow011_1K
49 Ground107_1K   50 Snow014_1K     51 Ground080_1K   52 Snow015_1K
53 Snow008C_1K    54 Ground047_1K   55 Ground003_1K   56 Ground011_1K
57 Ground020_1K   58 Ground097_1K   59 Ice004_1K
```

`Ground003`, `Ice002`, and `Ice004` ship no AO map; the processor generated its
neutral 1x1 white fallback. None of the nineteen ship a metalness map, so
`metallic_roughness.png` carries `B=0` as usual for these libraries.

This batch also changed what is stored: only `bevy_ready/` is committed now,
for the new materials and retroactively for the previous 44. The raw ambientCG
download is read solely by `prepare_bevy_textures.py` and never at runtime, so
434 source files (323 MB) were removed. Despite adding nineteen materials,
`game_node/assets/textures/` shrank from 586 MB to 414 MB, and the Docker image
(`COPY . .`) shrinks by the same amount.

Registering textures costs nothing at load time. `preload_required_textures`
walks `Texture::iter().filter(|t| manifest.includes(*t))`, so the game fetches
only the sets a session's JSONL actually references; the editor fetches
`preview*.webp` only for the textures it is currently displaying. The bitset
ceiling is `TEXTURE_MANIFEST_CAPACITY` = 128, so 60 of 128 slots are used.

`RoofingTiles005_1K`, `Tiles072_1K`, and `Wood004_1K` had processed
`bevy_ready/` folders but no enum variant, so they were unreachable; they were
deleted in this batch (18 MB). The texture directory and the `Texture` enum are
now exactly in step: 60 folders, 60 variants.

---

## 15. Known Open Issues / Follow-ups

1. ~~**Warmup reads the now-paused frame counter.**~~ **Fixed.**
   `tick_warmup` now takes `Res<RenderFrameCounterResource>`, which
   ticks every render frame regardless of `stop_rendering`. Warmup
   progresses to completion even if the controller toggles
   `stop_rendering = true` before the 20 post-decode warmup frames
   have rendered. `WarmupState.all_loaded_at_frame` now stores a
   render-frame index, not a FixedUpdate index.
2. **Native warmup is unconditional.** It costs ~few hundred ms at
   startup on native, where the original stall was less severe.
   Consider `#[cfg(target_arch = "wasm32")]`-gating the spawn — not
   urgent.
3. **No portable photon timestamp from wgpu.** The render-world marker is
   captured after `present()`, which schedules presentation but does not prove
   compositor latch or light emission. Keep the photodiode for critical runs.
4. **Trial-0 still shows residual drift in some sessions**, mostly from
   browser vsync alignment on the first few frames. Not blocking.
5. **The "Pay attention to the object's details" instruction is web-only.**
   It lives in `TEXT_EN` / `TEXT_DE` in
   [controller_main.js](controller_main.js); `controller_python/controller.py`
   has no equivalent line, so a native session does not show it. Mirror it if
   native sessions should read the same instructions.
6. **Software/physical clock alignment is calibration-dependent.** The
   controller input event, Bevy present marker, and external DAQ have separate
   clock origins. `app_start_unix_ns` maps the controller event clock; the
   photodiode/DAQ protocol must establish the presentation-to-light mapping.

---

## 16. Assumptions for Sub-1 ms Stimulus Onset Accuracy

### Hardware
- [ ] Display at stable known refresh rate (e.g. 60.000 Hz ±0.01 Hz).
- [ ] `PresentMode::Fifo` active (toggle with **V**).
- [ ] No thermal throttling during the session.
- [ ] Photodiode response ≤0.1 ms; DAQ timestamp ≤0.1 ms.
- [ ] Photodiode at top edge (~0.1 ms scanout vs ~16 ms at bottom).

### Software
- [ ] Native build for timing-critical sessions.
- [ ] No other GPU-heavy apps running.
- [ ] Within-trial `Δpresent` has no unexpected >1.5×-median outliers and no
      >3×-median freeze events during the experimental block.
- [ ] Calibration at session start AND end; `T_offset` std-dev <0.5 ms.
- [ ] Controller never writes `READ_ONLY_FIELDS`.

### Analysis
- [ ] Use the photodiode transition as authoritative onset; if a calibrated
      software estimate is required, use matched `present_elapsed_secs + T_offset`.
- [ ] Exclude trials with render gaps, anomalous `r_dt`, or
  >1 ms `T_offset` drift.
- [ ] Align using the alternating W/B photodiode pattern, not absolute
  color.

---

## 17. Pre-Experiment Checklist

1. `cargo build --release -p game_node`
2. `cargo build --release -p shared --features python`
3. `cp target/release/libshared.so controller_python/monkey_shared.so`
4. Start game; start controller; start monitor `python controller_python/monitor.py --hz 60`.
5. Monitor sanity:
   - `g_dt` ≈ `r_dt` ≈ 1/display_refresh (16.67 ms on 60 Hz, 8.33 ms on
     120 Hz). Both clocks are vsync-driven now (§8), so any divergence
     between them is a bug.
   - `gaps = 0`, `dups = 0`, `frz = 0`, `out% = 0.0%`.
6. Press **B** to enable photodiode. Verify `pdi` alternates.
7. Run photodiode calibration (§10). Record `T_offset`.
8. Verify `T_offset` std-dev <0.5 ms over ≥100 transitions.
9. Run experimental block.
10. Re-calibrate at session end; verify drift <0.5 ms.

---

## 18. Timing Field Reference

All counters tick on the same vsync schedule (see §8). The only
difference between the two pairs is the pause behavior under
`stop_rendering` / `is_animating`.

```
Timeline:     ──── Render frames (vsync) ────────────────────────────
                  │         │         │         │
                  ▼         ▼         ▼         ▼
  render_frame:   8121      8122      8123      8124 (process-wide ID; log rebases)
  render_elapsed: 0.000     .017      .033      .050 (round clock sampled in Last)
  present_elapsed:8.417     8.434     8.451     8.468 (after matching wgpu present)
  photodiode:     W         B         W         B    (final state sampled in Last)

  frame_number:   8150      8151      8152      8153 (process-wide; log rebases)
  elapsed_secs:  0.000     .017      .033      .050 (pauses on stop_rendering)

  T_offset:    ◄──────────────────────────────────▶  (constant, photodiode-measured)
```

The external photodiode transition is the actual display-onset measurement.
`present_elapsed_secs + T_offset` is a calibrated software estimate whose
accuracy must be demonstrated on the apparatus. Within-trial
`present_elapsed_secs` deltas measure software presentation-marker pacing;
they do not prove that every submitted image reached the eye.

---

## 19. Hosted web server + per-trial logging

`deploy_backend/log_server.py` (FastAPI + uvicorn) replaces static web
hosting. It serves the **`deploy_frontend/`** bundle **behind a cookie gate**
and receives the per-trial logs the web controller used to bundle into a client
ZIP. `deploy_frontend/` holds `index.html`, `login.html`, `tutorial.html`, the
browser-compatible `video_tutorial/*.mp4` files, `controller_main.min.js`, and
symlinks `game_node` / `assets` / `trials_config`
back into the repo (so the frontend's relative paths and the wasm build dir are
unchanged). Static realpaths are contained under `REPO_ROOT` so those symlinks
resolve but nothing outside the project is reachable; `out/server_logs/` is
explicitly excluded from static serving.

### Auth
- Two argon2 password hashes in env (`PLAYER_PW_HASH`, `ADMIN_PW_HASH`) +
  `SECRET_KEY`. `POST /login` verifies (constant-time) and sets a signed,
  HttpOnly, SameSite=Strict cookie (`itsdangerous`) carrying `{role}`.
- A single ASGI middleware gates **every** path (only `/login` is public) and
  stamps COOP/COEP on all responses (so `SharedArrayBuffer` works on
  `localhost` dev and behind Caddy in prod alike — Caddy only does TLS). This
  is why guessing `index.html`/`trial_editor.html` fails without a cookie.
- `role=admin` is additionally required for `/admin/*`. `GET /me` returns the
  role; `index.html` reads it to pick the player vs admin landing.
- Login is rate-limited per IP (`LOGIN_MAX`/`LOGIN_WINDOW`).
- **Paradigm 2 login** (optional): `PLAYER2_PW_HASH` + `PLAYER2_TRIALS` (a
  file name in the trial library). It is a `player` cookie with
  `paradigm: 2`; `/me` then returns `trials`, and `index.html` fetches that
  file into `sessionStorage` `custom_trials_jsonl`/`custom_trials_name` (the
  same hand-off as admin "select trial"), so `controller_main.js` is unchanged
  and `session_info.paradigm` records the file. A paradigm-1 player page clears
  those keys. Login is refused (503) if the file is missing, and a failed fetch
  stops the page, so it never falls back to paradigm 1.
- **Paradigm-1 name check**: on Continue, a paradigm-1 player page calls
  `GET /name_check?name=` (yes/no only). It warns if the sanitized name already
  exists as a participant folder under any `out/server_logs/<date>/`, or
  contains a `P1_WARN_KEYWORDS` entry (default `kjpp,vrsafe`); the page then
  asks (EN/DE `confirm`) whether running paradigm 1 is correct.

### Pages (`index.html`, role-rendered, plus `tutorial.html`)
- **player**: name → required EN/DE video tutorial → instructions (black bg,
  fullscreen/main-monitor/20-min/per-trial-save notes) → two-step Play
  (fullscreen → boot).
- **admin**: the original landing + a name field (test play); `upload_trial`
  (validates a `.jsonl`, `POST /admin/trials/save` to the library, selects it);
  `select_trial` (popup over `/admin/trials/list` with per-row use / ★default /
  rename / delete → `/admin/trials/{make_default,rename,delete}`); a "Make
  selected the default" button; and a **data popup** that browses
  `/admin/list` (navigate), `/admin/file` (view inline) + a "Download this
  folder (.zip)" button → `/admin/zip`.
- `login.html` is a standalone password page.
- **tutorial**: both player Continue and admin Play navigate to
  `tutorial.html`. It chooses the `_english.mp4` / `_german.mp4` asset from the
  existing session language, resets completion when the language changes,
  enables Continue only on `ended`, exits native/document fullscreen on end,
  then returns to the textual instructions. The source videos in repository
  `video_tutorial/` are high-resolution/120-fps masters; browser-compatible
  H.264 Level 4.1, 1080p/30-fps copies live in
  `deploy_frontend/video_tutorial/`. FastAPI serves
  them with `video/mp4` MIME and byte-range support through the authenticated
  static bundle. Docker excludes the large masters and includes the web copies.

### Trial-config library
- `trials_config/trials/` holds all saved trials; the active default is
  `trials_config/trials/trials.jsonl` and its backup is `trials_old_default.jsonl`.
  `controller.py` (default arg), `controller_main.js` (`TRIALS_PATH`) and
  `trial_editor.html` (`fetch('./trials/trials.jsonl')`) all read that path.
- `/admin/trials/save|delete|rename` operate on names validated by `_trial_path`
  (basename, `.jsonl`, no traversal). `/admin/trials/make_default` renames the
  current `trials.jsonl` → `trials_old_default.jsonl` and copies the selected
  file in (the selected one stays in the library).

### Storage
- `POST /log {relpath, content}` writes
  `out/server_logs/<server-date>/<relpath>` with the same atomic
  tmp+`os.replace` as `controller.py`. The top folder is the **server's date**,
  so a day folder holds every player that played that day. `relpath` is built by
  the client as `<name>/<name>_<YYYY-MM-DD_HH-MM-SS>/level_NNN/<HHMMSS>/…` — a
  per-session `<name>_<timestamp>` folder (captured once per play in
  `_sessionFolderName()`) so repeat plays never collide; inside it the
  `level_NNN/<HHMMSS>/trials` shape is byte-identical to a native run, so
  `tools/verify_trial_logs.py out/server_logs/<date>/<name>/` reads it directly.
  `relpath` is validated against traversal.
- `GET /admin/zip?path=` recursively compresses the selected folder on the fly
  (`path=''` → everything); the zip's internal layout matches the previous
  web-version session ZIP. Nothing is stored zipped.

### Reliability model (`controller_main.js`)
- `pending: Map<relpath, json>` holds **only unconfirmed** trials/summaries.
  `saveTrialLog` enqueues the trial + the running summary (same relpath ⇒
  overwrites the prior unsent summary; mirrors `_flush_level_summary`).
- `flushPending()` POSTs each item; on HTTP 200 it's **deleted from memory**.
  A `setInterval(flushPending, 3000)` retries after transient drops.
- There is **no client ZIP / download** (JSZip, `downloadLogs`, the download
  popup, the `allTrialLogs`/`levelSummaries` retention, the long-press / Ctrl+D
  download triggers, and `vendor/jszip.min.js` were all removed). At end of
  game (last level or 20-min cap) `showEndPopup()` shows `pending.size` and the
  sender keeps retrying until it reaches 0 ("All data saved"). If the player
  closes early, the still-unsent trials are lost (by design).

### Deploy
`deploy_backend/Caddyfile` (HTTPS) + `deploy_backend/monkey-log-server.service`
(systemd, `Restart=always`, runs `python -m uvicorn deploy_backend.log_server:app`
from the repo root). Run on a VM with a **persistent disk** under
`out/server_logs/`; HTTPS is mandatory (SAB / cookies / fullscreen).

---

## 20. Heart rate band (Polar H9, web only)

Optional. A participant can connect a Polar H9 chest band before playing; its
packets are then written into every trial log. Web Bluetooth only, so this
exists in the web controller alone: Chromium browsers on desktop and Android,
not Firefox, not Safari, not any browser on iPhone/iPad. Chrome on Linux needs
`chrome://flags/#enable-web-bluetooth`.

### What the band gives
One packet about once a second on the standard Heart Rate service: a smoothed
bpm value and zero, one or two RR intervals (1/1024 s units). No timestamp, no
raw ECG, no accelerometer. The only time available is the packet's arrival on
the laptop.

**Only the heart rate service is touched.** Reading the band's other services
on an unpaired link makes the OS start a pairing; nothing confirms it and the
link is dropped 30 s later. `polar_hr.js` requests access to `heart_rate` only.

### Files
- [deploy_frontend/polar_hr.js](deploy_frontend/polar_hr.js) — packet parser,
  `PolarSession` (connect with retries, packet + event buffers,
  `takeTrialLog`), the pure `buildTrialLog`, and the canvas plots.
- [deploy_frontend/index.html](deploy_frontend/index.html) — the band page
  (`#hr-step`), EN/DE text in the existing `I18N_*` tables, the 10 s silence
  watchdog, the 1.5 s notice, and `window.hrBand`.
- [controller_main.js](controller_main.js) — `trialStartPerformanceMs` and the
  `hr_info` / `hr_meas` / `hr_measurements` fields in `saveTrialLog`.
- [tools/tests/test_polar_hr.js](tools/tests/test_polar_hr.js) — tests for
  the parser, the trial-log block and the plot series:
  `node tools/tests/test_polar_hr.js`.

### Page flow
The name step (and the admin landing) has a "Connect heart rate band
(optional)" button that opens the band page: instructions, Connect, then
status, heart rate and RR plots, and a details toggle (packet-interval
histogram, raw packets, log). Back is held until 5 s of packets have arrived.

A page change drops a Web Bluetooth link and a page cannot restore it without
the device chooser. So **while a band is connected, the tutorial is shown in an
iframe** over the landing page (`openTutorial()`); `tutorial.html` reports its
end with `postMessage` when embedded. With no band, the tutorial is the plain
page change it always was.

Lost band — a disconnect event, or 10 s without a packet (Chrome on Linux does
not always report the loss): a notice is shown for 1.5 s and the game carries
on while `PolarSession` reconnects in the background (1 s, then doubling up to
10 s between tries; no click needed for a band the page already has). Packets
sent while the link was down are lost; `connection_events` records both ends.

### Log schema
Level summary, top level: `hr_measurements` — true once a trial of that level
saved at least one packet.

Trial log, top level:
```
"hr_info": {
  "device": "Polar H9 20FCA238",
  "trial_start_elapsed_secs": 51.33,   controller clock, switch to PLAYING
  "trial_end_elapsed_secs": 56.39,     controller clock, trial log written
  "units": { ... },
  "connection_events": [ { "elapsed_secs": 12.40, "event": "connected" } ]
},
"hr_meas": [
  { "arrival_elapsed_secs": 50.96, "hr": 62, "rr_ms": [984.375], "raw": "10 3e f0 03" }
]
```
- `hr_info` is `null` and `hr_meas` is `[]` when no band was ever connected
  (always the case for `controller.py`, which writes them for schema parity).
- All times are seconds on the **controller clock** — the clock of
  `check_input_event_elapsed_secs`, zero at `session_info.app_start_unix_ns` —
  stored as 32-bit floats like `present_elapsed_secs`.
- **The web controller clock starts at the game start**: `APP_START_*` in
  `controller_main.js` are set right before `wasm_main()`. Bevy creates
  `Time<Real>` (the zero of `present_elapsed_secs`) a moment later while it
  builds, so packets, input events and frames compare directly, with
  controller-clock times reading late by that constant moment (expected
  milliseconds; not measured, and the logs cannot resolve it below about
  ±40 ms). An exact zero would need the game to export its clock. The value
  must stay fixed for the session: both clocks run on `performance.now()`, so
  there is no drift to correct, and moving the zero mid-session would shift
  later trials against earlier ones.
- The sessions of 2026-10-05 predate this: their controller clock started when
  the script loaded, 0.94–1.52 s before the game's. Align them by subtracting
  the session's median of `check_input_event_elapsed_secs` −
  `present_elapsed_secs` over the frames that carry an input event.
- Events: `connected`, `disconnected`, `silent` (10 s without packets, written
  just before the `disconnected` it causes).
- **Each trial log holds every packet since the previous trial log**: the black
  screen before the trial, the trial, its door animation. Packets before
  `trial_start_elapsed_secs` belong to the black screen. Reading the logs in
  order gives the unbroken stream, which the RR chain needs.
- The first trial also holds everything since the band connected; packets from
  before the controller started have negative times. Packets after the last
  trial are not saved.

### What the timing supports (measured on one H9, Chrome/Linux)
- RR intervals: about 1 ms each; anything derived from them is solid.
- bpm: a running average over roughly the last 15 beats; not for timing.
- Beat time on the laptop clock: a packet is typically ~1 s old on arrival
  (wait for the band's 1 Hz send, then for a radio slot). Anchoring a whole
  run on its fastest packet is good to tens of ms at best.
- Controller clock vs frame clock, first full session (58 trials, 4.5 min,
  recorded with the old controller-clock zero):
  `trial_start_elapsed_secs` minus the first `present_elapsed_secs` of the
  trial was 1.105–1.147 s with no drift, and `app_start_unix_ns` +
  `trial_end_elapsed_secs` matched `timestamp_end` within 2 ms.
- Strap taken off mid-session: a few garbage RR values, then ~10 s of packets
  repeating the last bpm with no RR, then `00 00` packets (0 bpm) for ~14 s,
  then the disconnect. Packets keep arriving, so neither the silence watchdog
  nor `hr_measurements` notices; only a non-empty `rr_ms` means real beats.
- The link ran at a 480 ms connection interval on Linux (arrivals in 480 ms
  steps, ~18 s from connect to first packet). The page cannot change this.

---

## 21. Polar H10 + Verity Sense clock sync test page (web only)

A standalone test page, not part of the game: it streams a Polar H10 and a
Polar Verity Sense over Web Bluetooth and measures each sensor's clock against
the laptop's. It is the testbed for adding these sensors to the trial logs
(§20 covers the H9, which has no clock and no accelerometer). Same browser
support as §20.

### Files
- [deploy_frontend/polar_pmd.js](deploy_frontend/polar_pmd.js): the Polar
  Measurement Data (PMD) protocol (control point, settings, frame decoding,
  delta-compressed frames), `PmdRecorder` (every frame with its arrival time
  and device timestamp), the sync estimates, and `PmdDevice` (Web Bluetooth,
  automatic reconnection). Follows the Android sources of the official Polar
  BLE SDK.
- [deploy_frontend/polar_sync_test.html](deploy_frontend/polar_sync_test.html):
  the page. Open `/polar_sync_test.html` on the hosted server, or locally with
  `python3 -m http.server -d deploy_frontend` and http://localhost:8000/polar_sync_test.html.
- [tools/tests/test_polar_pmd.js](tools/tests/test_polar_pmd.js): the SDK's
  own parser test vectors, plus simulated sensors with known offset, drift and
  Bluetooth delays: `node tools/tests/test_polar_pmd.js`.

### Clock model
Every PMD frame carries the device's timestamp (ns since 2000-01-01) of its
last sample; the page spreads the frame's samples back to the previous frame's
timestamp, as the SDK does. Device times are "dev ms" (since the device's
first frame), laptop times are `performance.now()` ms (the clock of
`KeyboardEvent.timeStamp`), and each device gets a mapping
`laptop = dev + c + s·dev` (c offset, s drift; s·1e6 = ppm):
- **Arrivals**: a frame never arrives before its last sample, so the lowest
  points of arrival − dev lie on a line whose slope is the drift. Its offset
  is late by the smallest Bluetooth delay (unknown). Its drift is wrong when
  every frame waits the same time for a radio slot (frame period a multiple
  of the connection interval): the wait then absorbs the drift until it
  wraps. The page reports this as "locked" (median within-window delay
  spread < 2 ms); the tests reproduce it.
- **Press block**: 10 spacebar presses; each is a keydown time and an
  accelerometer impact (largest sample-to-sample change, onset at half the
  peak deviation from the level 30–150 ms before, interpolated). Offset =
  median of keydown − onset. It includes the keyboard's own delay; that
  delay cancels against the game's keypress times (same keyboard) but not
  against what is on screen.
- **Knock block**: knocks seen by both sensors give one sensor's offset
  through the other's (normally the H10 through the Verity Sense, which is
  worn on the pressing forearm).
- **Session sync**: a press block at the start ("Start sync") and one at the
  end ("End sync"), with whichever sensor feels the presses (the H10 pod held
  between the fingers, or the forearm wearing the Verity Sense); every
  connected sensor that feels them is synced. The session table gives per
  sensor the drift between the syncs (± from their standard errors), the
  precision between them (±½·√(se₁²+se₂²) mid-session) and the failure
  modes: a sync that did not take, a clock jump between the syncs or since
  the start, an implausible drift (> 100 ppm), undecoded frames; link losses
  and locked arrivals are reported as information.
- Offset from the latest block; drift from a line through the blocks once
  they span at least 60 s, otherwise from the arrivals. A block sets an offset
  only if at least half its presses (3 knocks) are found and their SD ≤ 15 ms.
- **Clock jumps** (the H10 resets to 2019-01-01 after a shutdown) are found
  from the arrivals (> 0.5 s early, or > 2 s late for 8 frames) and start a
  new segment; calibrations never cross segments.
- **Disconnections**: the page reconnects by itself (no click needed for a
  device it already has) and restarts the streams; the device clock keeps
  running, so the calibration still holds unless the clock jumped. A link that
  is up but silent for 8 s is dropped and reconnected.

### Download (.jsonl)
One JSON object per line: `meta` (clock definitions, `time_origin_ms`),
`device` (name, `t0_ns`, clock segments, final `mapping`, `envelope`,
`calibrations`), `frame` (arrival `t`, device `ts` as a decimal string, raw
`hex`, decoded values `v`, `first_dev_ms`/`dt_ms` for the samples,
`first_laptop_ms` through the final mapping), `hr` (standard heart rate
service), `event` (connections, streams, clock jumps), `key`, `block` (every
press/knock with its onset and offset).

### Checked so far (simulation only, no real sensor yet)
Headless Chrome with a fake `navigator.bluetooth` (drift +400 / −250 ppm,
random radio waits, jolts at each keypress/knock): both final mappings within
1–2.6 ms of the true clocks (plus the 8 ms simulated keyboard delay) after two
minutes; reconnection and clock-jump handling worked. A 52 Hz accelerometer
misses about 1 knock in 5 and places each press within about ±9 ms
(sampling phase); 200 Hz within about ±2 ms.

## 22. Polar H10 + Verity Sense on the site (clock-synced heart rate)

The band page of §20 also takes a Polar H10 or a Polar Verity Sense ("Polar
Sense …" in the chooser). Their heart rate is recorded exactly like the H9's;
in addition their accelerometer syncs the sensor's clock to the controller
clock (§21's press method), and the H10's ECG times every beat on that clock.
An H9's files are unchanged.

### Files
- [deploy_frontend/polar_hr.js](deploy_frontend/polar_hr.js) — `PolarSession`
  opens the measurement service on the same link (a `PolarPmd.PmdDevice` with
  its own reconnection and heart rate listener switched off), streams the
  accelerometer (fastest rate, 8 g) and the ECG (H10, 130 Hz) or optical
  signal (Verity, 55 Hz), runs the syncs (`sync()`), times beats
  (`_timeBeats`), builds the trial-log block (`_pmdTrialLog`), keeps the trial
  files for the re-send, and writes `hr_sync.json`.
- [deploy_frontend/polar_pmd.js](deploy_frontend/polar_pmd.js) —
  `detectRPeaks`, `matchBeats`, `pickSettings`, `bufferFromFrames`.
- [deploy_frontend/index.html](deploy_frontend/index.html) — the sync box on
  the band page and in the end popup, EN/DE texts, the space bar capture.
- [controller_main.js](controller_main.js) — `saveTrialLog`: `useLogger`
  (the controller's retrying queue and the session folder), `hr_ecg` /
  `hr_ppg` in the log, `keepTrialFile` after sending.
- Tests: `node tools/tests/test_polar_pmd.js` (R-peaks, matching, motion
  spikes, regular hearts) and `node tools/tests/test_polar_hr_sync.js` (a
  simulated H10 session: start sync, 80 trials, end sync, re-send; no end
  sync; no sync; sensor switched off mid-session).

### Flow
1. Band page: for an H10, switch it on and pair it in the operating system's
   Bluetooth settings first, then connect and complete the sync here within
   50 seconds. The sync box asks for 10 firm space bar presses about a second apart
   with the sensor in the pressing hand (H10: unclipped, fingers
   on both electrodes; Verity: on the arm of that hand). While presses are
   collected the space bar does nothing else. Accepted when at least half of
   the presses (and 3) were felt and their offsets' SD ≤ 15 ms; otherwise the
   box says why and offers a retry. Not required to go back.
2. Game: every trial log carries the beat times from the start sync (status
   `start`).
3. End popup (shown by the game): the same sync again; the save status waits
   below it, with Skip. Once accepted, every trial file of the session is
   re-timed with both syncs (drift corrected) and queued again under its own
   path (the server overwrites it); the sensor's streams are stopped.

### Trial log additions (H10 / Verity only)
- `hr_meas[].beat_elapsed_secs` — the R-peak ending the packet's last RR, on
  the controller clock; null without RR, without a sync, or unmatched.
  `arrival_elapsed_secs` keeps its meaning.
- `hr_info`: `firmware`, `hr_beat_source` (`ecg_r_peak`; null for the
  Verity: its pulses are not timed on the page), `hr_beat_signal_hz`,
  `hr_beats_reported`, `hr_beats_timed`, `hr_rr_check_sd_ms` (SD of ECG R–R
  minus the band's RR over matched beats), `sync_info` { `status` (`start` |
  `end` | `start+end` | null), `start` / `end` { `elapsed_secs` (first press),
  `sensor`, `acc_hz`, `acc_range_g`, `presses_used`, `sd_ms` }, `drift_ppm`
  (> 0: the sensor's clock runs fast), `precision_ms` (one standard error of
  the clock mapping at the trial's middle; only with both syncs), `problems` }.
  `units` documents every field.
- `hr_ecg` (H10) / `hr_ppg` (Verity): every frame since the previous trial
  log, as the heart rate rows are split: `arrival_elapsed_secs`,
  `first_elapsed_secs` (first sample, synced; null when unsynced), `dt_ms`
  (sample spacing on the sensor clock), `uV` or `ppg0..2`, `ambient`.
- `<name>/<session>/hr_sync.json` — every sync attempt: presses (keydown,
  impact onset, residual, used or why not) and the accelerometer from 3 s
  before the first press to 1 s after the last (≈ 70 kB per H10 sync).

### Beat timing
R-peaks: slope-energy bursts ≥ 250 ms apart above 15 % of the local typical
beat (the 4th largest within ±3 s, fewer at the ends of a stretch), refined
to the extremum of the dominant polarity by a parabola. Matching: within one
connection the band reports every beat, so its RR values added up place the
beats up to one anchor; R-peaks on those places (±10 ms) confirm an anchor.
The anchor supported by most of the ±8 neighbouring beats wins, ties (a very
regular heart) going to the shortest beat-to-arrival delay over ±30 beats
(an anchor one beat late puts some beat after its packet). A beat is timed
only if that anchor has a peak at its place one RR after another peak, so a
beat whose R-peak is lost under a motion spike stays null rather than taking
a neighbour's.

### Edge cases
- **Link lost**: reconnected in the background; the streams restart (a stream
  left running on the sensor is restarted). The sensor's clock keeps running,
  so the syncs stay valid; beats during the gap are lost.
- **Sensor switched off** (its clock restarts): detected as a clock jump; a
  new clock segment, which only a later sync can time — the end sync times
  the part after it (status `end`), the start sync the part before.
- **Measurement service unusable** (e.g. the link drops while it opens): heart
  rate rows as for an H9, status null, the reason in `problems`; retried at
  the next connection.
- **No end sync** (skipped, tab closed), or only an end sync: files keep
  status `start` (or `end`); the drift is not corrected (the sensor's clock
  is taken as exact), so times are off by about 1–3 ms per minute away from
  the sync, and `precision_ms` is null. Drift from packet arrival times is
  not used: in the 2026-11-13 test it was within 5 ppm on an H10 but off by
  300 and 8000 ppm on a Verity Sense (true drift about 40 ppm).
- **Presses too fast**: a press sooner than 500 ms after the previous one is
  neither counted nor measured (the hand is still moving, and at 52 Hz the
  jolts run together).
- **Re-send after midnight**: the server files by its own date, so the
  re-timed copy lands in the next day's folder; the older copy keeps status
  `start`.
- **Memory**: the session's trial files stay in memory until the end sync
  (≈ 200 kB each).

### Checked (simulation only)
Node: over 40 seeds × 4 noise levels (≈ 4,800 beats each), every matched
beat within 0.7 ms of its true R-peak (4 ms at 120 µV noise); no beat
matched to a neighbour's peak except 1 in ≈ 4,800 with a perfectly constant
heart, motion spikes and 2–4 ms of detector disagreement together. A
simulated session: 397 of 397 beats timed, drift 23.6 ppm (true 25).
Headless Chrome, real `index.html` with a fake H10: start sync, 18 trials, a
link drop and reconnection, end sync and re-send; 101 of 112 beats timed (the
others during the in-hand presses and the drop), beat times a constant
5.6 ± 0.3 ms after the true beats (the simulated 8 ms keyboard delay less the
late impact pick), drift 39 ppm (true 40). Fake H9: files unchanged. Fake
Verity: synced at 52 Hz (standard deviation 6.4 ms), optical frames saved.
