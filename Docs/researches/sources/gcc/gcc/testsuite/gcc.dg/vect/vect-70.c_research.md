# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-70.c

## Purpose
This GCC vector testsuite file exercises alignment-sensitive vectorization in `tree-vect`. The source comment frames it as: Keep execution time down..

## Important APIs/data structures
Defined functions: main. Key data structures: structs s, test1. Compile-time parameters come from macros such as N. Attributes affecting code generation include noinline. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
Execution centers on main. The file contains 2 `for` loops; representative headers are i = 0; i < OUTERN; i++, j = NINTS - 1; j < N - NINTS + 1; j++. There are 6 explicit conditional branches, which is relevant to if-conversion and masked-operation coverage. Scalar validation loops are fenced with `#pragma GCC novector` so correctness checks do not interfere with the loop being measured. Runnable cases call `check_vect()` before executing the hot loop so unsupported targets are filtered out consistently.

## Dependencies
Direct includes: <stdarg.h>, "tree-vect.h". Target prerequisites: vect_int. Compilation depends on test harness options such as --param vect-max-peeling-for-alignment=0 -fdump-tree-optimized-details-blocks.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for alignment-sensitive vectorization. Non-trivial helper call sites include NINTS, N, abort, check_vect. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Alignment assumptions are central; regressions could silently change whether GCC peels, versions, or vectorizes the loop. Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome.

## Test/build signals
Primary harness mode is `run`. Runtime validation is present via `check_vect()` plus explicit array/value checks. The file includes scalar-only verification loops to keep correctness checks separate from optimization evidence.
