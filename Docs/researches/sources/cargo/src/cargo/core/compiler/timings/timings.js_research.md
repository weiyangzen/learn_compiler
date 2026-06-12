# Research: sources/cargo/src/cargo/core/compiler/timings/timings.js

## Purpose
This script renders Cargo's timing report in the browser. It consumes serialized timing data emitted by `report.rs`, computes graph geometry, draws SVG pipeline and concurrency graphs, and wires up interactive controls for filtering, scaling, and dependency highlighting.

## Important APIs/data structures
- Global data inputs: `UNIT_DATA`, `CONCURRENCY_DATA`, `CPU_USAGE`, and `DURATION`.
- Runtime state: `HIT_BOXES`, `LAST_HOVER`, `UNIT_COORDS`, `REVERSE_UNIT_DEPS`, `REVERSE_UNIT_RMETA_DEPS`, `UNIT_BY_INDEX`.
- Geometry helpers: `scale_to_graph_width`, `width_to_graph_scale`, `graph_dimension`, `split_ticks`, `compute_unit_coords`, `measure_text_width`.
- `SvgRenderer` class with `render_pipeline_graph`, `render_timing_graph`, `_draw_graph_axes`, `_draw_dep_lines`, `_draw_legend`, and `_roundedRect`.
- `hl(i)`: dependency-line hover highlighter.

## Control flow
At load time, the script initializes scale controls from the current viewport, reads CSS variables from the document, and precomputes reverse dependency maps from `UNIT_DATA`. `SvgRenderer.render_pipeline_graph` filters units by minimum duration, computes per-unit coordinates and section overlays, draws axes, grid lines, unit rectangles, dependency arrows, and a legend, then replaces the `pipeline-container` content with an SVG.

`render_timing_graph` performs a similar pass for queue-state data. It derives Y-axis scale from the maximum active/waiting/inactive count, plots CPU usage as a filled region, and draws step lines for inactive, waiting, and active units. Both renderers share axis/tick generation and legend support.

The bottom control block registers `oninput` or `change` handlers for the minimum-duration slider, scale slider, and renderer radio buttons, rerendering graphs inside `try/catch` blocks and logging any errors to the browser console.

## Dependencies
- DOM elements with specific IDs such as `scale`, `min-unit-time`, `pipeline-container`, and `timing-container`.
- CSS custom properties injected by the HTML template.
- A separate `setupRenderer(...)` function is referenced by renderer selection, so this file expects that symbol to exist in the report page environment.

## Integration points
- Tight schema coupling with `report.rs`: property names like `unit.i`, `unit.sections`, `unblocked_units`, and `unblocked_rmeta_units` are hardcoded.
- Uses SVG strings rather than a framework, so any HTML template changes to container IDs or controls must stay synchronized.
- The hover behavior depends on `data-unblocked` and `data-unblocked-by` attributes produced during pipeline rendering.

## Risks
- Global mutable state is shared across renders, which keeps the implementation simple but raises regression risk if future renderers diverge.
- `measure_text_width` and client-width-derived scale defaults make layout somewhat browser-dependent.
- The code assumes well-formed timing data; for example `split_ticks` throws if its fallback loop iterates too long, and missing `setupRenderer` would break renderer switching.
- `get_codegen_section_x` returns `null` during pure check-style builds; callers rely on downstream SVG omission rather than explicit validation.

## Test/build signals
- Console errors are the main runtime failure signal in the browser.
- The generated SVG output visibly reflects section presence, dependency highlighting, and scale/filter controls, making browser-based snapshot or screenshot testing feasible.
- Hard caps like `MAX_GRAPH_WIDTH = 4096` and minimum widths provide stable rendering bounds that can be asserted in UI tests.
