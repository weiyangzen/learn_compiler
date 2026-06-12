# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-cond-1.c

## Purpose
This GCC vector testsuite file exercises conditional expression vectorization in `tree-vect`.

## Important APIs/data structures
Defined functions: main. Compile-time parameters come from macros such as M, N. Attributes affecting code generation include noinline. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
Execution centers on main. The file contains 2 `for` loops; representative headers are j = 0; j < M; j++, i = 0; i < N; i++. There are 1 explicit conditional branch, which is relevant to if-conversion and masked-operation coverage. Scalar validation loops are fenced with `#pragma GCC novector` so correctness checks do not interfere with the loop being measured. Runnable cases call `check_vect()` before executing the hot loop so unsupported targets are filtered out consistently.

## Dependencies
Direct includes: "tree-vect.h". Target prerequisites: vect_condition.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for conditional expression vectorization. Non-trivial helper call sites include check_vect, abort. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Alignment assumptions are central; regressions could silently change whether GCC peels, versions, or vectorizes the loop.

## Test/build signals
Primary harness mode is `run`. Runtime validation is present via `check_vect()` plus explicit array/value checks. The file includes scalar-only verification loops to keep correctness checks separate from optimization evidence.
