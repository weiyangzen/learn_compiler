# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-cond-5.c

## Purpose
This GCC vector testsuite file exercises conditional expression vectorization in `tree-vect`. The source comment frames it as: Double reduction with cond_expr is not supported, since even though the order of computation is the same, but vector results should be reduced to scalar result, which can'be done for cond_expr..

## Important APIs/data structures
Defined functions: main. Compile-time parameters come from macros such as K. Attributes affecting code generation include __aligned__(__BIGGEST_ALIGNMENT__, noinline. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
Execution centers on main. The file contains 4 `for` loops; representative headers are k = 0; k < K; k++, j = 0; j < K; j++, i = 0; i < K; i++, and 1 more. There are 1 explicit conditional branch, which is relevant to if-conversion and masked-operation coverage. Scalar validation loops are fenced with `#pragma GCC novector` so correctness checks do not interfere with the loop being measured. Runnable cases call `check_vect()` before executing the hot loop so unsupported targets are filtered out consistently.

## Dependencies
Direct includes: <stdarg.h>, "tree-vect.h". Target prerequisites: vect_condition.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for conditional expression vectorization. Non-trivial helper call sites include __aligned__, check_vect, abort. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome.

## Test/build signals
Primary harness mode is `run`. Runtime validation is present via `check_vect()` plus explicit array/value checks. The file includes scalar-only verification loops to keep correctness checks separate from optimization evidence.
