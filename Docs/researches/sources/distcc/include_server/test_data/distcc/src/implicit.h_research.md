# Research: sources/distcc/include_server/test_data/distcc/src/implicit.h

## Purpose
Declares the helper that infers the real compiler invocation when distcc is used in explicit mode.

## Important APIs/Data Structures
Single prototype: `int dcc_find_compiler(char **argv, char ***);`

## Control Flow
Callers pass the current argv vector and receive a rewritten compiler argument vector.

## Dependencies
No local includes; the header is intentionally minimal.

## Integration Points
`distcc.c` uses `dcc_find_compiler` after detecting invocation via the `distcc` executable name.

## Risks
The unnamed output parameter in the prototype reflects old C style and gives little self-documentation, increasing caller ambiguity.

## Test/Build Signals
Although tiny, it matters as a declaration dependency for the `distcc.c` entry-point flow.
