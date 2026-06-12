# Research: sources/gcc/gcc/text-art/types.h

## Purpose
Defines the foundational geometry, style, text, and storage types for the text-art subsystem.

## Important APIs/Data Structures
Key data types include canvas, table, theme, array2, named_color, kind, to, style_manager. Important member-function surfaces include move. Notable direct dependencies include cpplib.h, pretty-print.h.

## Control Flow
The header mainly declares types, contracts, and inline helpers; detailed control flow lives in the corresponding implementation files or in downstream callers.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to cpplib.h, pretty-print.h.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are assertion-backed invariants, subsystem-wide type invariants such as 7-bit style IDs and coordinate separation. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
For headers, the primary signal is successful compilation and linkage of downstream translation units.
