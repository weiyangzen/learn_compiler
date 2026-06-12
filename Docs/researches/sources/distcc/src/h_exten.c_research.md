# Research: sources/distcc/src/h_exten.c

## Purpose
- Minimal CLI probe for `dcc_find_extension`.

## Important APIs/Data Structures
- Single-function program using `main`.
- Calls `dcc_find_extension` and prints the located suffix.

## Control Flow
- Exits with usage text unless exactly one filename argument is supplied.
- Invokes the filename helper and prints the discovered extension string, if any.

## Dependencies
- Depends on filename utilities through unlisted declarations in the shared distcc headers/util layer.
- Uses standard logging and stdio facilities.

## Integration Points
- Useful for quickly validating extension parsing rules that feed source/object classification in `filename.c`.

## Risks
- Very narrow harness; behavior is only as representative as `dcc_find_extension`.
- No memory ownership or edge-case exploration beyond the supplied filename.

## Test/Build Signals
- Clearly a developer smoke-test binary.
- Rebuilding it catches link/signature drift in the filename utility surface.
