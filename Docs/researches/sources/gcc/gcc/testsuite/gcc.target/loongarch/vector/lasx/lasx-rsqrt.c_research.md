# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-rsqrt.c

## Purpose
This compile-only test ensures that reciprocal square root expressions are lowered to dedicated LASX reciprocal-square-root instructions for both float and double under fast-math.

## Important APIs/Data Structures
- Float arrays `a[8]`, `b[8]`; double arrays `da[4]`, `db[4]`.
- External scalar declarations `sqrtf(float)` and `sqrt(double)`.
- `foo1()` computes `1 / sqrtf(b[i])`; `foo2()` computes `1 / sqrt(db[i])`.

## Control Flow
Each function is a simple loop sized to exactly one LASX vector. The optimizer should recognize the reciprocal-square-root idiom and lower it to `xvfrsqrt.s` or `xvfrsqrt.d`.

## Dependencies
- `-O2 -mlasx -ffast-math`.
- GCC math simplification and vectorization.
- LoongArch LASX reciprocal-square-root backend support.

## Integration Points
- Validates idiom recognition across both precision modes.
- Confirms that math transformations feed directly into LoongArch vector instruction selection.

## Risks
- The test does not inspect refinement sequences or final accuracy.
- Vectorization failure can invalidate the expected instruction pattern even if scalar math folding still works.

## Test/Build Signals
- Required assembler signals: `xvfrsqrt.s` and `xvfrsqrt.d`.
- No runtime component; failures isolate compile-time optimization/lowering behavior.
