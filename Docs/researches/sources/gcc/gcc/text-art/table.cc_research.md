# Research: sources/gcc/gcc/text-art/table.cc

## Purpose
Implements table/grid layout, geometry solving, border painting, and canvas rendering.

## Important APIs/Data Structures
Key data types include text_art, table_cell_sizes. Important member-function surfaces include table_cell_content, move, paint_to_canvas, table_dimension_sizes, paint_cell_contents_to_canvas, table, set_cell, size_t. Notable direct dependencies include config.h, system.h, coretypes.h, pretty-print.h, diagnostic.h, selftest.h, text-art/selftests.h, text-art/table.h.

## Control Flow
The translation unit also registers selftests under `CHECKING_P`, so part of its control flow is dedicated to executable golden tests. At runtime it participates in a paint-style flow where geometry is computed first and then rendered into a canvas.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to config.h, system.h, coretypes.h, pretty-print.h, diagnostic.h, selftest.h, text-art/selftests.h, text-art/table.h.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are assertion-backed invariants, geometry solving, spanning-cell layout, and border topology. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
Checking builds exercise selftests such as text_art_table_cc_tests.
