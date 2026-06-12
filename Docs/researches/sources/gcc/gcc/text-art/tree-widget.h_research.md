# Research: sources/gcc/gcc/text-art/tree-widget.h

## Purpose
Declares the tree-widget interface used for hierarchical text-art dumps.

## Important APIs/Data Structures
Key data types include dump_widget_info, tree_widget. Important member-function surfaces include move. Notable direct dependencies include text-art/canvas.h, text-art/widget.h.

## Control Flow
The header mainly declares types, contracts, and inline helpers; detailed control flow lives in the corresponding implementation files or in downstream callers.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to text-art/canvas.h, text-art/widget.h.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are two-phase size/allocation contracts. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
For headers, the primary signal is successful compilation and linkage of downstream translation units.
