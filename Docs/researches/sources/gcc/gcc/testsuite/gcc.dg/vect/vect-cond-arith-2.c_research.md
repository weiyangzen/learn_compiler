# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-cond-arith-2.c

## Purpose
This GCC vector testsuite file exercises conditional arithmetic idioms in `tree-vect`.

## Important APIs/data structures
Defined functions: __GIMPLE.

## Control flow
Execution centers on __GIMPLE. There are 1 explicit conditional branch, which is relevant to if-conversion and masked-operation coverage.

## Dependencies
Compilation depends on test harness options such as -fgimple -fdump-tree-optimized -ffast-math. DejaGnu action mode: compile.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for conditional arithmetic idioms. Non-trivial helper call sites include __GIMPLE, startwith, neg_xi, __BB, __PHI, _Literal, x_8. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Alignment assumptions are central; regressions could silently change whether GCC peels, versions, or vectorizes the loop. Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome.

## Test/build signals
Primary harness mode is `compile`.
