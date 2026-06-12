# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-alias-check-4.c

## Purpose
This GCC vector testsuite file exercises alias-check versioning in `tree-vect`. The source comment frames it as: We allow a and b to overlap arbitrarily..

## Important APIs/data structures
Defined functions: f1, f2, f3. Key data structures: structs s1, s2, s3. Compile-time parameters come from macros such as N.

## Control flow
Execution centers on f1, f2, f3. The file contains 2 `for` loops; representative headers are int i = 0; i < N; ++i, int i = 0; i < N - 1; ++i.

## Dependencies
Target prerequisites: vect_int. Compilation depends on test harness options such as --param vect-max-version-for-alias-checks=0 -fopt-info-vec-all. DejaGnu action mode: compile.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for alias-check versioning. Non-trivial helper call sites include f1, f2, f3. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome.

## Test/build signals
Primary harness mode is `compile`.
