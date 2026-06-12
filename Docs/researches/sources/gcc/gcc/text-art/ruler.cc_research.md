# Research: sources/gcc/gcc/text-art/ruler.cc

## Purpose
Implements labeled horizontal rulers that annotate coordinate ranges in text-art output.

## Important APIs/Data Structures
Important member-function surfaces include add_label, move, get_canvas_y, paint_to_canvas, rect_t, cell_t, coord_t, debug. Notable direct dependencies include config.h, system.h, coretypes.h, pretty-print.h, selftest.h, text-art/selftests.h, text-art/ruler.h, text-art/theme.h.

## Control Flow
The translation unit also registers selftests under `CHECKING_P`, so part of its control flow is dedicated to executable golden tests. At runtime it participates in a paint-style flow where geometry is computed first and then rendered into a canvas.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to config.h, system.h, coretypes.h, pretty-print.h, selftest.h, text-art/selftests.h, text-art/ruler.h, text-art/theme.h.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are assertion-backed invariants, greedy label-placement and overlap handling. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
Checking builds exercise selftests such as text_art_ruler_cc_tests.
