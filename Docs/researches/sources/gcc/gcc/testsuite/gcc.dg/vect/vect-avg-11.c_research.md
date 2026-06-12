# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-avg-11.c

## Purpose
This GCC vector testsuite file exercises average pattern recognition in `tree-vect`.

## Important APIs/data structures
Defined functions: main. Compile-time parameters come from macros such as N, SIGNEDNESS, BIAS. Builtin hooks used by the test include __builtin_abort. Attributes affecting code generation include noipa. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
Execution centers on main. The file contains 2 `for` loops; representative headers are __INTPTR_TYPE__ i = 0; i < N; ++i, int i = 0; i < N; ++i. There are 1 explicit conditional branch, which is relevant to if-conversion and masked-operation coverage. Scalar validation loops are fenced with `#pragma GCC novector` so correctness checks do not interfere with the loop being measured. Runnable cases call `check_vect()` before executing the hot loop so unsupported targets are filtered out consistently.

## Dependencies
Direct includes: "tree-vect.h". Target prerequisites: vect_int. Compilation depends on test harness options such as -fdump-tree-optimized.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for average pattern recognition. Non-trivial helper call sites include BASE1, BASE2, check_vect, volatile, __builtin_abort. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pattern-recognition coverage depends on middle-end canonicalization; small GIMPLE changes can invalidate dump-based expectations.

## Test/build signals
Primary harness mode is `run`. Runtime validation is present via `check_vect()` plus explicit array/value checks. The file includes scalar-only verification loops to keep correctness checks separate from optimization evidence.
