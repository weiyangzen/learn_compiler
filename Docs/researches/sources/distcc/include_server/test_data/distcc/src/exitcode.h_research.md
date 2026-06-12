# Research: sources/distcc/include_server/test_data/distcc/src/exitcode.h

## Purpose
Defines shared numeric exit codes for distcc client and server failures.

## Important APIs/Data Structures
`enum dcc_exitcode` includes codes such as `EXIT_DISTCC_FAILED`, `EXIT_PROTOCOL_ERROR`, `EXIT_COMPILER_MISSING`, `EXIT_RECURSION`, `EXIT_NO_HOSTS`, and `EXIT_TIMEOUT`.

## Control Flow
There is no runtime logic here; callers return or pass these codes to `exit()` paths so failures are stable and machine-readable.

## Dependencies
Standalone header guarded by `_DISTCC_EXITCODE_H`.

## Integration Points
Referenced by `distcc.c` for recursion failure and likely by other runtime components in the full distcc tree.

## Risks
Because the codes are constrained to `[1,255]`, additions must avoid collisions and preserve shell-visible semantics.

## Test/Build Signals
The explicit comments about shell exit-code range make this a contract file suitable for regression checks on error compatibility.
