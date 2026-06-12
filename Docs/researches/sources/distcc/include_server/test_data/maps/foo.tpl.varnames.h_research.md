# Research: sources/distcc/include_server/test_data/maps/foo.tpl.varnames.h

## Purpose
Provides an empty target for macro-generated include paths in `more_macros.c`.

## Important APIs/Data Structures
No declarations are present; only the path `maps/foo.tpl.varnames.h` matters.

## Control Flow
The file is expected to be included after `TEMPLATE_VARNAME(foo)` expands and stringizes to this path.

## Dependencies
None internally.

## Integration Points
This fixture validates that macro expansion, line splicing, and stringization can synthesize a nested include path.

## Risks
Because the file is empty, success must be inferred from dependency tracking rather than compiled output.

## Test/Build Signals
Its nested location and templated filename are the primary signals that `more_macros.c` resolved correctly.
