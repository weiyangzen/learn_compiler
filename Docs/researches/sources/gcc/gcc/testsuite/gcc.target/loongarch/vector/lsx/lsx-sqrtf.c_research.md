# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-sqrtf.c

## Purpose
This file is the conservative counterpart to `lsx-recip-sqrtf.c`: it checks that square-root-heavy loops stay on true square-root instructions and do not use reciprocal-square-root estimate instructions when unsafe math optimizations are explicitly disabled.

## Important APIs/data structures
It uses global `float[4]` arrays `a`, `b`, and `c`, declares `extern float sqrtf (float);`, and compiles with `-O2 -ffast-math -mrecip -mlsx -mfrecipe -fno-unsafe-math-optimizations`. The assembly oracles are `scan-assembler-times "vfsqrt.s" 3` and `scan-assembler-not "vfrsqrte.s"`.

## Control flow
Like the reciprocal-estimate variant, it defines `foo1`, `foo2`, and `foo3` for `a / sqrtf(b)`, `sqrtf(a / b)`, and `sqrtf(a)`, each over four elements. The expectation is that all three loops still lower through exact vector square-root instructions.

## Dependencies
This depends on the same vectorization and math recognition machinery as the estimate test, but it primarily validates the legality checks that should block reciprocal-square-root approximations when unsafe transforms are disabled.

## Integration points
The file probes the interaction between global optimization flags and the more restrictive `-fno-unsafe-math-optimizations` override. It makes sure the LSX backend receives strict-enough IR to emit `vfsqrt.s` rather than estimate-based sequences.

## Risks
The exact count of three `vfsqrt.s` instructions assumes one recognizable vectorized sqrt per function. Backend restructuring could affect count stability. The file still does not check numerical results directly.

## Test/build signals
The expected signal is successful compilation, exactly three `vfsqrt.s` occurrences, and no `vfrsqrte.s`. Any estimate opcode showing up means the safety gate is not being respected.
