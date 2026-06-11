## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc.c`
This is the central orchestration unit for AMD Display Core. It owns `struct dc` lifecycle, builds the OS-agnostic display object graph (`dc_context`, links, resource pool, current `dc_state`), validates stream/plane changes, and drives hardware programming through abstracted backends like `hwss`, `hwseq`, `link_srv`, `clk_mgr`, and DMUB services.

- Purpose:
  - Construct/destruct the display core and its per-ASIC services (`dc_create`, `dc_construct`, `dc_destruct`, `dc_destroy`).
  - Discover physical, USB4 DPIA, and virtual links (`create_links`, `create_link_encoders`).
  - Own the commit/update pipeline for full modesets and incremental flips (`dc_commit_streams`, `dc_commit_state_no_check`, `dc_commit_updates_for_stream`, `dc_update_planes_and_stream*`).
  - Expose runtime control for CRC, DRR, dithering, gamut/CSC, stereo, power states, DMUB messaging, PSR/Replay, memory clocks, underflow/QoS/debug capture.

- Important symbols and configuration:
  - `DC_BUILD_ID`, `CTX`, `DC_LOGGER`: file-local identity/logging helpers.
  - `dc_construct_ctx`, `dc_construct`, `dc_destruct`: core object setup/teardown; resource ownership is spread across BIOS, GPIO, link service, clocks, VM helper, bandwidth tables, and current state.
  - `create_links` / `destroy_links`: enumerates BIOS connectors, DPIA ports, and synthetic virtual links; updates `dc->link_count`, `lowest_dpia_link_index`, and `caps.num_of_internal_disp`.
  - `dc_commit_state_no_check`: main full-context commit path. It disables conflicting optimizations, optionally leaves VBIOS mode, prepares bandwidth, locks hardware, disables dangling planes, applies context to hardware, reprograms front-end state, optimizes clocks, updates DMUB stream mask, and swaps `current_state`.
  - Surface update classification:
    - `elevate_update_type`
    - `get_plane_info_update_type`
    - `get_scaling_info_update_type`
    - `det_surface_update`
    - `check_update_surfaces_for_stream`
    - These set `update_flags` and classify updates into `UPDATE_TYPE_FAST`, `MED`, or `FULL` plus lock scope (`STREAM`, `GLOBAL`, `LINK`).
  - Incremental update engines:
    - Legacy/monolithic path: `update_planes_and_stream_v2`
    - Split staged path: `update_planes_and_stream_v3`
    - Scratch-state driver: `dc_update_planes_and_stream_init/prepare/execute/cleanup`
    - `enum update_v3_flow` encodes whether the update reuses current context, needs a new context, or inserts a minimal intermediate state.
  - Minimal transition machinery:
    - `commit_minimal_transition_state`
    - `create_minimal_transition_state`
    - `commit_minimal_transition_state_in_dc_update`
    - `backup_and_set_minimal_pipe_split_policy`
    - Used to make MPO/ODM/SubVP topology changes seamless by temporarily disabling aggressive pipe-splitting policies.
  - Fast-path hardware programming:
    - `commit_planes_for_stream_fast`
    - `commit_planes_for_stream`
    - `commit_planes_do_stream_update`
    - These differentiate address-only and other lightweight updates from full front-end reprogramming.
  - Version/config gates:
    - Compile-time: `CONFIG_DRM_AMD_SECURE_DISPLAY`, `CONFIG_DRM_AMD_DC_FP`, `CONFIG_DRM_AMD_DC_DCN4_2`
    - Runtime: `dc->ctx->dce_version`, `dc->debug.*`, `dc->config.*`, `dc->caps.*`
    - Many behaviors are ASIC-generation-specific, especially fast update sequencing, SubVP, DMUB locks, FPS/ABM/PSR/Replay features.
  - DMUB/firmware hooks:
    - CRC forwarding, dirty-rect commands, AUX/DPIA inbox commands, outbox enablement, smart-power OLED, stream-mask/power notifications.
    - DMUB commands are built via `union dmub_rb_cmd` and often sent while locks are held.

- Dependencies and collaboration:
  - Heavy dependency on opaque service tables:
    - `dc->hwss` for hardware sequencing
    - `dc->hwseq->funcs` for low-level timing/update waits
    - `dc->res_pool->funcs` for validation, resource creation, and ASIC-specific behavior
    - `dc->link_srv` for link detection, DPMS, test patterns, DSC/MST/link training coordination
    - `dc->clk_mgr->funcs` for power/clock policy
    - `dc->ctx->dmub_srv` / DMCU for firmware-assisted features
  - Works directly with shared state types:
    - `dc_state`, `dc_stream_state`, `dc_plane_state`, `pipe_ctx`, `resource_context`, `dc_stream_status`
  - Uses helpers from neighboring modules rather than implementing policy locally: bandwidth validation, scaling param build, infoframe build, cursor programming, link encoder assignment, phantom stream management.

- Integration role:
  - This file is effectively the control plane for the display stack: display manager or higher DRM layers hand it streams/planes and it determines whether the change is a flip, a stream update, a full revalidation, or a staged topology transition.
  - It is also the boundary where software state and hardware state are intentionally kept in sync, including retaining/restoring `current_state`, mirroring update flags into stream/plane objects, and serializing hardware access around IPS/DMUB/SubVP locks.
  - `dc_debug.c` is directly used here for `update_surface_trace`, `post_surface_trace`, and `context_clock_trace`.

- Risks:
  - The file is extremely stateful and mutation-heavy; `stream` and `plane` objects are modified before/while new contexts are built, which is why backup/restore scratch paths exist. That makes ordering bugs easy.
  - Error handling is uneven: many helpers return `false`, some just `BREAK_TO_DEBUGGER()`, and a few allocation failures in setup/teardown paths rely on later global destruction to clean up partially initialized state.
  - Seamless/minimal transition logic is subtle and cross-cuts MPO, ODM, SubVP, deferred steady-state countdowns, and fast-flip policy. Small changes can create non-seamless transitions or underflow.
  - Hardware locking is fragmented across OTG locks, interdependent update locks, DMUB HW control locks, and SubVP locks; deadlock/order regressions are plausible.
  - Compile-time and ASIC-version conditionals change semantics materially, so behavior on one generation does not generalize safely to another.

- Study notes:
  - Read this in layers:
    1. Object lifecycle: `dc_create` through `dc_construct`/`dc_destruct`.
    2. Full commit path: `dc_commit_streams` and `dc_commit_state_no_check`.
    3. Incremental updates: `dc_check_update_surfaces_for_stream`, `update_planes_and_stream_state`, `commit_planes_for_stream*`.
    4. Seamless transition helpers and deferred minimal-state flow.
    5. DMUB/power/debug utility entry points.
  - The most important conceptual split is between:
    - validation/building a `dc_state`
    - programming hardware from that state
    - deciding whether a topology transition needs an intermediate minimal state.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_debug.c`
This file is a thin debug/logging helper for Display Core. It does not own hardware state; it formats surface-update details, clock snapshots, and enum values into readable strings.

- Purpose:
  - Emit verbose surface update traces when `dc->debug.surface_trace` is enabled (`update_surface_trace`, `post_surface_trace`).
  - Emit bandwidth/clock trace logs when `dc->debug.clock_trace` is enabled (`context_clock_trace`).
  - Convert common enums to readable text for diagnostics (`dc_status_to_str`, `dc_pixel_encoding_to_str`, `dc_color_depth_to_str`).

- Important symbols/configuration:
  - `SURFACE_TRACE(...)` and `CLOCK_TRACE(...)` are local logging gates around `DC_LOG_IF_TRACE` and `DC_LOG_BANDWIDTH_CALCS`.
  - `update_surface_trace` prints only fields present in the incoming `dc_surface_update`: flip address/meta address, plane format/tiling/alpha, and scaling rectangles/taps.
  - `context_clock_trace` currently prints the same DCN clock tuple twice under “Current” and “Calculated”; it is a formatting/debug convenience, not distinct data sources.
  - String helpers map `enum dc_status`, `enum dc_pixel_encoding`, and `enum dc_color_depth` to human-readable labels.

- Dependencies and collaboration:
  - Depends on `dc.h`, core types/status headers, and DM logging services.
  - Called from `dc.c` during update/optimization flows; it is not standalone logic.
  - Reads only in-memory state from `struct dc`, `dc_state`, and update payloads.

- Integration role:
  - Serves as the observability layer for the update/commit pipeline in `dc.c`.
  - Helps decode why a flip or validation path took a certain branch by exposing update payload contents and clock context.
  - String helpers are suitable for higher-level diagnostics or error reporting across the DC module.

- Risks:
  - Trace volume can be large; enabling `surface_trace` on hot flip paths likely has nontrivial log overhead.
  - `update_surface_trace` prints specific tiling substructures (`gfx8`, `gfx9`) directly, so callers must ensure the underlying union fields are meaningful for the surface.
  - String-return helpers return mutable `char *` instead of `const char *`; practical impact is low here, but the interface is looser than necessary.

- Study notes:
  - Treat this file as support code for understanding `dc.c`; its value is in revealing what the commit/update pipeline thinks changed.
  - If tracing an update classification issue, compare `dc.c`’s `update_flags` logic with the exact fields printed here.

