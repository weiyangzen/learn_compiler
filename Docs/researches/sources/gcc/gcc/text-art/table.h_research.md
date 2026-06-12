# Research: sources/gcc/gcc/text-art/table.h

## Purpose
Declares the table model, geometry helpers, and rendering interface for grid-based text-art.

## Important APIs/Data Structures
Key data types include table, table_geometry, representing, table_cell_content, cell_placement, table_cell_sizes, responsible, for. Important member-function surfaces include max, move. Notable direct dependencies include text-art/canvas.h, text-art/theme.h.

## Control Flow
The header mainly declares types, contracts, and inline helpers; detailed control flow lives in the corresponding implementation files or in downstream callers.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to text-art/canvas.h, text-art/theme.h.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are geometry solving, spanning-cell layout, and border topology. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
For headers, the primary signal is successful compilation and linkage of downstream translation units.
