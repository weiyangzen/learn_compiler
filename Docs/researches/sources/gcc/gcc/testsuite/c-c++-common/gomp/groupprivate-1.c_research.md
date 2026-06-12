# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/groupprivate-1.c

## Purpose
This feature-status compile test in GCC's `c-c++-common/gomp` suite records current parser acceptance and unimplemented messages for `groupprivate`. It uses `groupprivate-1.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `groupprivate`.

## Control Flow
The source contains little runtime logic beyond annotated declarations or target/task stubs. The test's real control flow is the compiler pipeline: parse `groupprivate`, then check no explicit diagnostic or dump assertions.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. Files expecting `sorry, unimplemented` messages depend on current front-end feature-gating rather than runtime support.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers.

## Risks
These files intentionally sit near unimplemented features, so behavior may flip from message-only to full semantic checking as support lands.

## Test/Build Signals
`dg-do` directives request `compile`. Feature-status expectations add 8 `dg-message` checks.
