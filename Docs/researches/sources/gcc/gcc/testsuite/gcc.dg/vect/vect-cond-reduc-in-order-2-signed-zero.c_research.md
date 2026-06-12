# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-cond-reduc-in-order-2-signed-zero.c

## Purpose
This GCC vector testsuite file exercises conditional reduction in `tree-vect`. The source comment frames it as: Make sure a -0 stays -0 when we perform a conditional reduction..

## Important APIs/data structures
Compile-time parameters come from macros such as N. Builtin hooks used by the test include __builtin_abort. Attributes affecting code generation include noinline, noclone, noinline, noclone, optimize ("0", optimize (1. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
The file contains 2 `for` loops; representative headers are int i = 0; i < n; i++, int i = 0; i < N; i++. There are 20 explicit conditional branches, which is relevant to if-conversion and masked-operation coverage.

## Dependencies
Direct includes: "tree-vect.h", <math.h>. Target prerequisites: vect_double. Compilation depends on test harness options such as ieee, -std=gnu99 -fno-fast-math.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for conditional reduction. Non-trivial helper call sites include N, reduc_plus_double, optimize, reduc_plus_double_ref, reduc_minus_double, reduc_minus_double_ref, volatile, signbit, and 1 more.

## Risks
Pattern-recognition coverage depends on middle-end canonicalization; small GIMPLE changes can invalidate dump-based expectations.

## Test/build signals
Primary harness mode is `run`.
