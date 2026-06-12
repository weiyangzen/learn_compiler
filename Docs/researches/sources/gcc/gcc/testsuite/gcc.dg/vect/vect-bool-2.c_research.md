# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-bool-2.c

## Purpose
This GCC vector testsuite file exercises boolean lane handling in `tree-vect`. The source comment frames it as: PR122128.

## Important APIs/data structures
Defined functions: foo.

## Control flow
Execution centers on foo. The file contains 1 `for` loop; representative headers are int i = 0; i < 1024; ++i.

## Dependencies
DejaGnu action mode: compile.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for boolean lane handling. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
The primary risk is behavioral drift in vectorizer profitability, legality checks, or dump output that changes whether the loop is recognized.

## Test/build signals
Primary harness mode is `compile`.
