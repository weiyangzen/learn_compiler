# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfnmadd_d.c

## Purpose
This file validates the negated fused arithmetic family for double lanes: `__lsx_vfnmadd_d` and `__lsx_vfnmsub_d`. It checks sign inversion, fused arithmetic behavior, and special-value propagation for two-lane double vectors.

## Important APIs/Data Structures
- `__lsx_vfnmadd_d(__m128d, __m128d, __m128d)`: negated fused multiply-add.
- `__lsx_vfnmsub_d(__m128d, __m128d, __m128d)`: negated fused multiply-subtract.
- `__m128d`: double-lane vector type used for operands and expected results.
- `ASSERTEQ_64(__LINE__, expected, actual)`: validates exact bit outcomes.
- Raw `unsigned long *` initialization preserves NaN payloads and sign bits.

## Control Flow
- The file begins with `vfnmadd_d` cases.
- It then transitions to `vfnmsub_d` cases in the same linear style.
- Each case explicitly writes operands, expected results, runs one intrinsic, and asserts immediately.
- No loops or helper wrappers are used.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- GCC DejaGnu test directives.

## Integration Points
- Integrated into the LoongArch LSX backend regression suite.
- Validates sign-sensitive fused instruction lowering beyond plain `vfmadd`/`vfmsub`.
- The grouped file structure makes it a shared regression point for both negated fused operations.

## Risks
- The filename mentions only `vfnmadd_d`, but `vfnmsub_d` coverage is equally important here.
- Inputs often look like captured backend bug patterns rather than pedagogical examples, which helps regression breadth but hurts readability.
- Bitwise comparison of special values can make the test brittle across policy shifts in NaN handling.

## Test/Build Signals
- Compiled with `-mlsx -w -fno-strict-aliasing`.
- Immediate assertions give precise failing-case location.
- A pass confirms both negated fused double intrinsics match the encoded LSX expectations.
