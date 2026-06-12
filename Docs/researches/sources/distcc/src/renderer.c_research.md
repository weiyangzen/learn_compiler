# Research: sources/distcc/src/renderer.c

## Purpose
Implements a custom GTK cell renderer that paints a strip-chart view of per-slot compilation history for the distcc monitor UI. It visualizes past task phases by coloring adjacent bars across a cell.

## Important APIs/data structures
- `DccCellRendererChart` extends `GtkCellRenderer` and stores a `struct dcc_history *history`.
- `dcc_cell_renderer_chart_new()` allocates the renderer through `g_object_new()`.
- `dcc_cell_renderer_chart_render()` is the core drawing hook and consumes `history->past_phases`, `history->len`, and `history->now`.
- The `"history"` GObject property is the only exposed state channel.

## Control flow
`dcc_cell_renderer_chart_get_type()` registers the subtype with GTK. `class_init()` installs the property handlers and render callback. At render time the code reads padding, computes a bar width from the visible cell width and history depth, walks the circular history buffer newest-to-oldest, and fills rectangles using `task_color[state]` for every phase except `DCC_PHASE_DONE`.

## Dependencies
Depends on GTK/GObject/GLib plus monitor-side types from `mon.h`, `renderer.h`, and phase enums from `distcc.h`/related headers. Rendering also relies on external `task_color[]`.

## Integration points
Used by the monitor UI rather than the compile daemon path. The object assumes callers set the `"history"` pointer before painting and that the monitor maintains the referenced `dcc_history` storage.

## Risks
The renderer uses a raw pointer property with no ownership management, so stale or freed history buffers would become UI-time crashes. It also trusts `history->len` to be nonzero and phase values to stay within the `task_color` table.

## Test/build signals
Build requires GTK/cairo headers and monitor-only code paths. There are no in-file tests; basic validation signal is successful type registration and visible strip-chart rendering in the monitor.
