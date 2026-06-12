# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/depobj-2.c

## Purpose
This compile-only acceptance test in GCC's `c-c++-common/gomp` suite covers the `depobj` directive and the type/locator rules around `omp_depend_t` objects. It uses `depobj-2.c` as a focused regression input rather than an application-level example. PR c++/98072.

## Important APIs/Data Structures
Primary OpenMP surface area: `depobj`. Local helper/API symbols: `foo`.

## Control Flow
Execution is driven through `foo` with OpenMP clauses attached directly to the key statements. The interesting control flow is not algorithmic work but whether the compiler accepts the clause grammar, binds names to the right loop/task context, and, when dump checks exist, lowers the construct to the expected internal representation.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. Dependence-oriented files connect clause parsing to OpenMP task or ordered-loop semantic rules that are shared across the front end and middle end.

## Risks
The main maintenance risk is silent semantic drift: if GCC broadens or narrows clause legality here, this focused regression should catch it before larger OpenMP tests mask the change.

## Test/Build Signals

