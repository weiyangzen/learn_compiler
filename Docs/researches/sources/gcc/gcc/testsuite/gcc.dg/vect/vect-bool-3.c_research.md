# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-bool-3.c

## Purpose
This GCC vector testsuite file exercises boolean lane handling in `tree-vect`.

## Important APIs/data structures
Defined functions: count_true.

## Control flow
Execution centers on count_true. The file contains 1 `for` loop; representative headers are int i = 0; i < len; i++.

## Dependencies
Target prerequisites: vect_int, vect_unpack. DejaGnu action mode: compile.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for boolean lane handling. Non-trivial helper call sites include count_true. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome.

## Test/build signals
Primary harness mode is `compile`.
