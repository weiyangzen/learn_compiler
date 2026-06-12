# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fpprec-1.c

## Purpose
This runtime test verifies SSE-backed implementations of built-in rounding operations across NaNs, infinities, signed zero, halfway values, and nearby representable doubles.

## Important APIs/data structures
Locally defined routines: `sse2_test`. Compiler builtins: `__builtin_nan, __builtin_inf, __builtin_memcmp`. Notable macros or defines: `NUM, CHECK`. Included support comes from `"sse2-check.h"`.

## Control flow
Execution flows through `sse2_test`, which calls the generated `check_*` routines. Each checker loops over the `x[]` corpus, computes one built-in rounding operation, and compares the raw bits against the corresponding `expect_*[]` table before aborting on the first mismatch.

## Dependencies
Source-level dependencies: `"sse2-check.h"`. Externally provided symbols or callbacks: `check_round, check_rint, check_floor, check_ceil, check_trunc`. Compiler-provided operations under test: `__builtin_nan, __builtin_inf, __builtin_memcmp`. The DejaGnu harness also depends on target gating: `/* { dg-require-effective-target sse2 } */`.

## Integration points
The primary integration point is DejaGnu: directives select the target, compiler flags, and final pattern checks that connect this source file to GCC’s regression suite. Compiler-option integration is explicit through `-O2 -fno-math-errno -fno-trapping-math -msse2 -mfpmath=sse`.

## Risks
The runtime checks compare raw bits, so they are intentionally strict about signed zero, NaN payload handling, and rounding-edge behavior. Any backend change that routes through a different instruction sequence or exception model can expose mismatches quickly.

## Test/build signals
DejaGnu mode: `run`. Build options: `-O2 -fno-math-errno -fno-trapping-math -msse2 -mfpmath=sse`. Target gating: `/* { dg-require-effective-target sse2 } */`. The file relies on its surrounding test harness rather than local scan directives.
