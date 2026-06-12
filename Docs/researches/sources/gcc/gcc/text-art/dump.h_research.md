# Research: sources/gcc/gcc/text-art/dump.h

## Purpose
Provides generic helpers for dumping objects through text-art widgets and canvases.

## Important APIs/Data Structures
Important callable entry points include dump_to_pp, dump_to_file, dump. Notable direct dependencies include tree-diagnostic.h, text-art/canvas.h, text-art/widget.h, text-art/dump-widget-info.h.

## Control Flow
The header mainly declares types, contracts, and inline helpers; detailed control flow lives in the corresponding implementation files or in downstream callers.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to tree-diagnostic.h, text-art/canvas.h, text-art/widget.h, text-art/dump-widget-info.h.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are API contract drift between declarations, implementations, and callers. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
For headers, the primary signal is successful compilation and linkage of downstream translation units.
