# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/xorsign-run.c

## Purpose
This file is a small runtime correctness test for scalar `copysign`-based sign transfer under `-mlsx`. It ensures the compiler's optimized implementation preserves simple positive and negative sign propagation cases for both float and double.

## Important APIs/Data Structures
Static globals `x` and `y` hold positive sign sources. `main` uses `__builtin_copysign` and `__builtin_copysignf` in four scalar expressions and calls `abort` if any result differs from the expected signed value.

## Control Flow
`main` evaluates four `if` conditions in sequence, each comparing a computed signed result against a literal expected value. Any mismatch aborts immediately; otherwise the function returns 0.

## Dependencies
The file depends on `abort` and on runtime LSX availability through `dg-require-effective-target loongarch_sx_hw`. It is compiled with `-O2 -mlsx`.

## Integration Points
This test complements the compile-only `xorsign.c` by checking semantic behavior on a scalar form of the same optimization idea. It guards the backend transformation that replaces multiply-by-copysign patterns with bitwise sign manipulation.

## Risks
The value set is tiny and does not cover NaNs, infinities, or signed zero, so it is a smoke test rather than exhaustive validation. It also relies on exact equality comparisons, which is acceptable here because the results are simple signed literals.

## Test/Build Signals
The file is a `dg-do run` test. Success means all four sign-transfer checks pass and `main` returns normally.
