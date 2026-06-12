# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/critical-1.c

## Purpose
This compile-only acceptance test in GCC's `c-c++-common/gomp` suite covers parsing and semantic checks for `critical` names and `hint` clauses. It uses `critical-1.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `critical`. Local helper/API symbols: `foo`.

## Control Flow
The source primarily routes control through `foo`. The test's real control flow is the compiler pipeline: parse `critical`, then check no explicit diagnostic or dump assertions.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers.

## Risks
The main maintenance risk is silent semantic drift: if GCC broadens or narrows clause legality here, this focused regression should catch it before larger OpenMP tests mask the change.

## Test/Build Signals

