# Research: sources/distcc/src/renderer.h

## Purpose
Declares the public GTK type interface for the strip-chart cell renderer used by the distcc monitor UI.

## Important APIs/data structures
- Type macros such as `DCC_TYPE_CELL_RENDERER_CHART` and the usual `G_TYPE_CHECK_*` wrappers expose the renderer to GTK callers.
- Forward declarations for `DccCellRendererChart` and `DccCellRendererChartClass` hide implementation details from consumers.
- `dcc_cell_renderer_chart_get_type()` and `dcc_cell_renderer_chart_new()` are the exported construction/type-registration APIs.
- `extern const guint dcc_max_history_queue;` and `extern GdkRGBA task_color[];` expose monitor rendering state maintained elsewhere.

## Control flow
This header has no runtime control flow. Its role is to let monitor code instantiate the renderer and bind it into GTK tree/list views.

## Dependencies
Assumes inclusion in a GTK/GObject build context; it uses `GType`, `GtkCellRenderer`, and `GdkRGBA` names without local includes.

## Integration points
Included by monitor-side code that needs to register or instantiate the renderer. It is the handshake layer between generic GTK model/view wiring and `renderer.c`.

## Risks
Because it exposes external globals for color/history sizing, consumers can become tightly coupled to monitor internals. Missing prerequisite GTK includes would also make this header fail to compile standalone.

## Test/build signals
Successful monitor builds and absence of unresolved GTK symbols are the main signals. There are no dedicated tests here; compatibility is inferred from `renderer.c` and UI integration.
