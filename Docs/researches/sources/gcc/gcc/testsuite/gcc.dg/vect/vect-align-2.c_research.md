# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-align-2.c

## Purpose
This GCC vector testsuite file exercises alignment analysis in `tree-vect`. The source comment frames it as: Compile time unknown misalignment. Cannot use loop peeling to align the store..

## Important APIs/data structures
Defined functions: main. Key data structures: structs foo. Compile-time parameters come from macros such as N. Attributes affecting code generation include packed, noinline. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
Execution centers on main. The file contains 2 `for` loops; representative headers are i=0; i<N; i++, j=0; j<N; j++. There are 1 explicit conditional branch, which is relevant to if-conversion and masked-operation coverage. Scalar validation loops are fenced with `#pragma GCC novector` so correctness checks do not interfere with the loop being measured. Runnable cases call `check_vect()` before executing the hot loop so unsupported targets are filtered out consistently.

## Dependencies
Direct includes: <stdlib.h>, <stdarg.h>, "tree-vect.h". Target prerequisites: vect_int.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for alignment analysis. Non-trivial helper call sites include fbar, abort, malloc, check_vect. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Alignment assumptions are central; regressions could silently change whether GCC peels, versions, or vectorizes the loop. Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome.

## Test/build signals
Primary harness mode is `run`. Runtime validation is present via `check_vect()` plus explicit array/value checks. The file includes scalar-only verification loops to keep correctness checks separate from optimization evidence.
