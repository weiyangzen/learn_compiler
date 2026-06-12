# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-issignaling-2.c

## Purpose
Tests `__builtin_issignaling` on decimal floating-point types, especially distinguishing signaling NaNs from quiet NaNs, infinities, zeros, and ordinary numbers.

## Important APIs/Data Structures
`f1` through `f6` are simple wrappers around `__builtin_issignaling` for `_Decimal32`, `_Decimal64`, and `_Decimal128`, with both constant and parameterized forms. Globals `x`, `y`, and `z` are decimal variables used after a memory clobber to force runtime loads.

## Control Flow
`main` first checks a few constant-return wrappers, then uses `asm volatile("" : : : "memory")` to prevent unwanted constant propagation before testing variable inputs and inline constructed decimal NaNs/infinities. It mutates `x`, `y`, and `z` to signaling NaNs and confirms the wrapper results change accordingly.

## Dependencies
The file depends on decimal floating-point support (`dfp`), `-fsignaling-nans`, decimal builtin constructors like `__builtin_nansd32`, and `__builtin_abort`.

## Integration Points
This is a runtime semantic regression for decimal FP builtins, a corner of GCC that is separate from the usual binary float paths. It checks both constant-folded and runtime-evaluated cases.

## Risks
Decimal floating-point support is target-dependent and often less heavily used, so regressions here can be backend-specific. The test’s correctness also depends on the memory clobbers being sufficient to block over-constant-folding.

## Test/Build Signals
`dg-do run` plus `dg-require-effective-target dfp` means the target must support decimal floating point and the resulting executable must pass all signaling/quiet classification checks at runtime.
