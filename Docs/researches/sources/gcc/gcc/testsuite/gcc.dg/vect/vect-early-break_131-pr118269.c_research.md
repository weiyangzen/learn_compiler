# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-early-break_131-pr118269.c

## Purpose
This GCC vector testsuite file exercises early-break vectorization in `tree-vect`.

## Important APIs/data structures
Defined functions: func_1.

## Control flow
Execution centers on func_1. The file contains 2 `for` loops; representative headers are ; l_1375; l_1375--, ; func_1_l_1370;. There are 1 explicit conditional branch, which is relevant to if-conversion and masked-operation coverage. It contains 1 `break` statement, so the vectorizer must preserve early-exit semantics.

## Dependencies
Compilation depends on test harness options such as vect_early_break, -O3. DejaGnu action mode: compile.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for early-break vectorization. Non-trivial helper call sites include func_1.

## Risks
Early-exit semantics are fragile because vector code must preserve the first-terminating iteration.

## Test/build signals
Primary harness mode is `compile`.
