# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_debug.c

Source group: `group-001384-73d6ead95564`
Grouped report: `Docs/researches/groups/group-001384-73d6ead95564_research.md`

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
