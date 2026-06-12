# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfmax_s.c

## Purpose
This source validates LSX single-precision per-lane max behavior with `__lsx_vfmax_s`. It checks four float lanes across zeros, mixed signs, equal operands, unusual payloads, and patterns that exercise lane-by-lane independence.

## Important APIs/Data Structures
- `__lsx_vfmax_s(__m128, __m128)`: returns per-lane float maxima.
- `__m128`: vector type used for inputs and expected outputs.
- `ASSERTEQ_32(__LINE__, expected, actual)`: verifies four 32-bit lanes bitwise.
- `int *` lane stores encode raw float payloads directly.

## Control Flow
- `main` is a straight-line list of independent cases.
- For each case, both operand vectors are populated lane by lane.
- The intrinsic is called once and the result is validated immediately.
- The function exits with `return 0` after all cases run.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- GCC testsuite directives through `dg-options`.

## Integration Points
- Part of GCC’s LoongArch LSX target validation.
- Ensures max-selection semantics are correct at the intrinsic/backend boundary.
- The file complements the double-precision max/min file but remains single-operation scoped to `vfmax_s`.

## Risks
- Some operand values are not self-documenting floats, so the reasoning behind expected maxima must be inferred from raw IEEE-754 bits.
- Because output comparison is exact, backend changes in special-value handling can trip regressions.
- The generic shared local declarations add noise and obscure the fact that only `__m128` is meaningful here.

## Test/Build Signals
- Compiled with `-mlsx -w -fno-strict-aliasing`.
- `ASSERTEQ_32` associates failures with exact case lines.
- Passing indicates correct acceptance and code generation for `__lsx_vfmax_s`.
