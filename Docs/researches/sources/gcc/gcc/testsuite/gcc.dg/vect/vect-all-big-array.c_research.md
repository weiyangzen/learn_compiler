# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-all-big-array.c

## Purpose
This GCC vector testsuite file exercises aggregate vectorizer smoke coverage in `tree-vect`. The source comment frames it as: **************************************************.

## Important APIs/data structures
Defined functions: main. Compile-time parameters come from macros such as N. Attributes affecting code generation include noinline. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
Execution centers on main. The file contains 5 `for` loops; representative headers are i = 0; i < N; i++, i = 0; i < N/2; i++, i = 1; i <=N-4; i++, and 2 more. There are 9 explicit conditional branches, which is relevant to if-conversion and masked-operation coverage. Scalar validation loops are fenced with `#pragma GCC novector` so correctness checks do not interfere with the loop being measured. Runnable cases call `check_vect()` before executing the hot loop so unsupported targets are filtered out consistently.

## Dependencies
Direct includes: <stdarg.h>, "tree-vect.h". Target prerequisites: vect_int, vect_float. Compilation depends on test harness options such as bind_pic_locally.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for aggregate vectorizer smoke coverage. Non-trivial helper call sites include icheck_results, abort, fcheck_results, fbar_mul, fbar_add, ibar_add, fbar1, fbar2, and 2 more. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome.

## Test/build signals
Primary harness mode is `run`. Runtime validation is present via `check_vect()` plus explicit array/value checks. The file includes scalar-only verification loops to keep correctness checks separate from optimization evidence.
