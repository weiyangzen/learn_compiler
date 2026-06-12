# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-avg-14.c

## Purpose
This GCC vector testsuite file exercises average pattern recognition in `tree-vect`.

## Important APIs/data structures
Compile-time parameters come from macros such as SIGNEDNESS, BIAS.

## Control flow
Control flow is deliberately minimal: a single loop body is compiled and then validated through DejaGnu dump expectations.

## Dependencies
Direct includes: "vect-avg-11.c". Target prerequisites: vect_int. Compilation depends on test harness options such as -fdump-tree-optimized.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for average pattern recognition. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
The primary risk is behavioral drift in vectorizer profitability, legality checks, or dump output that changes whether the loop is recognized.

## Test/build signals
Primary harness mode is `compile`.
