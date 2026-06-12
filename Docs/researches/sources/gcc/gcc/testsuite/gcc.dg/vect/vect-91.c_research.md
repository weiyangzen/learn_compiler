# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-91.c

## Purpose
This GCC vector testsuite file exercises alignment-sensitive vectorization in `tree-vect`. The source comment frames it as: Disabling epilogues until we find a better way to deal with scans..

## Important APIs/data structures
Compile-time parameters come from macros such as N, OFF. Attributes affecting code generation include noinline. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
The file contains 1 `for` loop; representative headers are i = 0; i < N; i++. There are 1 explicit conditional branch, which is relevant to if-conversion and masked-operation coverage.

## Dependencies
Direct includes: <stdarg.h>, "tree-vect.h". Target prerequisites: vect_int. Compilation depends on test harness options such as --param vect-epilogues-nomask=0 -fdump-tree-optimized-details-blocks, --param vect-max-peeling-for-alignment=0. DejaGnu action mode: compile.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for alignment-sensitive vectorization. Non-trivial helper call sites include OFF, main2, main3. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Alignment assumptions are central; regressions could silently change whether GCC peels, versions, or vectorizes the loop. Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome.

## Test/build signals
Primary harness mode is `compile`.
