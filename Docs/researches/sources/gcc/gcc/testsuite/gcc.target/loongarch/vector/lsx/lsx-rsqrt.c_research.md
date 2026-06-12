# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-rsqrt.c

## Purpose
This file validates reciprocal-square-root lowering for both float and double loops written as `1 / sqrt(x)`.

## Important APIs/data structures
It declares `extern float sqrtf (float);`, `extern double sqrt (double);`, and uses `float a[4], b[4]` and `double da[2], db[2]`. The key assembly expectations are `vfrsqrt.s` and `vfrsqrt.d`.

## Control flow
`foo1` iterates over four floats and computes `a[i] = 1 / sqrtf (b[i])`. `foo2` iterates over two doubles and computes `da[i] = 1 / sqrt (db[i])`. Under `-O2 -mlsx -ffast-math`, the optimizer should vectorize both loops and select reciprocal-square-root LSX instructions.

## Dependencies
The test depends on fast-math enabling algebraic contraction around `1/sqrt(x)`, recognition of math library sqrt calls, and LSX support for both single- and double-precision reciprocal-square-root instructions.

## Integration points
It links frontend calls to scalar math functions with middle-end math simplification and LoongArch vector lowering. It complements the `vfrsqrte` estimate tests by targeting the `vfrsqrt.*` instructions specifically.

## Risks
The test only scans for presence of the reciprocal-square-root mnemonics and does not forbid fallback scalar code or auxiliary refinement instructions. It also assumes the math-call recognition path remains stable.

## Test/build signals
The source passes when compilation succeeds and the assembly contains both `vfrsqrt.s` and `vfrsqrt.d`. Missing either instruction suggests broken pattern recognition or backend support for that FP width.
