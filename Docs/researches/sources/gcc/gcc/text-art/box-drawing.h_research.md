# Research: sources/gcc/gcc/text-art/box-drawing.h

## Purpose
Declares the box-drawing lookup API used by themes and renderers.

## Important APIs/Data Structures
Important callable entry points include get_box_drawing_char. Notable direct dependencies include text-art/types.h.

## Control Flow
The header mainly declares types, contracts, and inline helpers; detailed control flow lives in the corresponding implementation files or in downstream callers.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to text-art/types.h.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are API contract drift between declarations, implementations, and callers. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
For headers, the primary signal is successful compilation and linkage of downstream translation units.
