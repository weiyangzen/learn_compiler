# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-alias-check-3.c

## Purpose
This GCC vector testsuite file exercises alias-check versioning in `tree-vect`. The source comment frames it as: Intended to be larger than any VF..

## Important APIs/data structures
Defined functions: f1, f2, f3, f4, f5, f6, f7, f8, and 7 more. Key data structures: structs s, t, u, v. Compile-time parameters come from macros such as N.

## Control flow
Execution centers on f1, f2, f3, f4, f5, f6, f7, f8, and 7 more. The file contains 3 `for` loops; representative headers are int i = 0; i < N; ++i, int i = 0; i < GAP; ++i, int i = 0; i < GAP * 2; ++i.

## Dependencies
Target prerequisites: vect_int. Compilation depends on test harness options such as --param vect-max-version-for-alias-checks=0 -fopenmp-simd. DejaGnu action mode: compile.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for alias-check versioning. Non-trivial helper call sites include N, f1, f2, f3, f4, f5, f6, f7, and 9 more. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome.

## Test/build signals
Primary harness mode is `compile`.
