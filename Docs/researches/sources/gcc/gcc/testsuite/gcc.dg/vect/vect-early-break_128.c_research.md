# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-early-break_128.c

## Purpose
This GCC vector testsuite file exercises early-break vectorization in `tree-vect`.

## Important APIs/data structures
Defined functions: test4. Compile-time parameters come from macros such as N.

## Control flow
Execution centers on test4. The file contains 1 `for` loop; representative headers are int i = 0; i < N; i+=2. There are 2 explicit conditional branches, which is relevant to if-conversion and masked-operation coverage. It contains 2 `break` statements, so the vectorizer must preserve early-exit semantics.

## Dependencies
Target prerequisites: vect_early_break, vect_int. Compilation depends on test harness options such as vect_early_break. DejaGnu action mode: compile.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for early-break vectorization. Non-trivial helper call sites include test4. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome. Early-exit semantics are fragile because vector code must preserve the first-terminating iteration.

## Test/build signals
Primary harness mode is `compile`.
