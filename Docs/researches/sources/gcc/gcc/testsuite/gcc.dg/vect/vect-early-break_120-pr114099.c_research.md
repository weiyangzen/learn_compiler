# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-early-break_120-pr114099.c

## Purpose
This GCC vector testsuite file exercises early-break vectorization in `tree-vect`.

## Important APIs/data structures
Defined functions: t1. Builtin hooks used by the test include __builtin_unreachable. Attributes affecting code generation include noreturn.

## Control flow
Execution centers on t1. The file contains 1 `for` loop; representative headers are int i = 1; i < l; i++. There are 2 explicit conditional branches, which is relevant to if-conversion and masked-operation coverage.

## Dependencies
Target prerequisites: vect_early_break, vect_int. Compilation depends on test harness options such as vect_early_break, -O3. DejaGnu action mode: compile.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for early-break vectorization. Non-trivial helper call sites include n, t1, __builtin_unreachable. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pattern-recognition coverage depends on middle-end canonicalization; small GIMPLE changes can invalidate dump-based expectations.

## Test/build signals
Primary harness mode is `compile`.
