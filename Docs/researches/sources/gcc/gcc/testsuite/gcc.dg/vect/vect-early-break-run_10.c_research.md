# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-early-break-run_10.c

## Purpose
This GCC vector testsuite file exercises early-break vectorization in `tree-vect`.

## Important APIs/data structures
Compile-time parameters come from macros such as N.

## Control flow
It contains 1 `break` statement, so the vectorizer must preserve early-exit semantics.

## Dependencies
Direct includes: "vect-early-break-template_2.c". Target prerequisites: vect_early_break_hw, vect_int. Compilation depends on test harness options such as vect_early_break, -Ofast.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for early-break vectorization. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
The primary risk is behavioral drift in vectorizer profitability, legality checks, or dump output that changes whether the loop is recognized.

## Test/build signals
Primary harness mode is `compile`.
