# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-92.c

## Purpose
This GCC vector testsuite file exercises alignment-sensitive vectorization in `tree-vect`. The source comment frames it as: Disabling epilogues until we find a better way to deal with scans..

## Important APIs/data structures
Defined functions: main. Compile-time parameters come from macros such as N. Attributes affecting code generation include __aligned__(__BIGGEST_ALIGNMENT__, noinline. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
Execution centers on main. The file contains 5 `for` loops; representative headers are i = 0; i < NITER - 2; i++, i = 0; i < 10; i++, i = 0; i < NITER; i++, and 2 more. There are 4 explicit conditional branches, which is relevant to if-conversion and masked-operation coverage. Scalar validation loops are fenced with `#pragma GCC novector` so correctness checks do not interfere with the loop being measured. Runnable cases call `check_vect()` before executing the hot loop so unsupported targets are filtered out consistently.

## Dependencies
Direct includes: <stdarg.h>, "tree-vect.h". Target prerequisites: vect_float. Compilation depends on test harness options such as --param vect-epilogues-nomask=0 -fdump-tree-optimized-details-blocks.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for alignment-sensitive vectorization. Non-trivial helper call sites include __aligned__, NITER, abort, main2, main3, check_vect. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Alignment assumptions are central; regressions could silently change whether GCC peels, versions, or vectorizes the loop. Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome.

## Test/build signals
Primary harness mode is `run`. Runtime validation is present via `check_vect()` plus explicit array/value checks. The file includes scalar-only verification loops to keep correctness checks separate from optimization evidence.
