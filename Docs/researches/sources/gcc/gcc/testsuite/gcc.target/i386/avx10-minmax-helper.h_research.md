# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10-minmax-helper.h

## Purpose
- This header is the reference-value engine for AVX10 min/max tests covering bf16, fp16, fp32, and fp64 edge cases.
- It encodes NaN propagation, signed-zero behavior, magnitude-based modes, and mask-merging rules so runtime tests can compare vector results against precise scalar expectations.

## Important APIs/data structures
- Preprocessor surface: AVX10MINMAX_HELPERFUNC_INCLUDED, SNAN_float, SNAN_flag_float, QNAN_float, QNAN_flag_float, SNAN_double, SNAN_flag_double, QNAN_double.
- Named functions: CHECK_EXP_MINMAX.
- Intrinsics/builtins referenced: __builtin_nansf, __builtin_nanf, __builtin_nans, __builtin_nan, __builtin_nansf16, __builtin_nanf16, __builtin_nansf16b, __builtin_fabsf16, __builtin_fabsf, _mm_minmax_.
- Important data structures are the `union_<type>` aliases created by `Union_Data`, plus the `CHECK_EXP_MINMAX`, `CMP`, `MINMAX`, `UNIT_TEST`, and `SCALAR_UNIT_TEST` macro families.

## Control flow
- Reference computation flows through the `MINMAX` macros: decode the immediate, resolve NaN/sign/magnitude rules via `CMP`, build per-lane reference arrays, then compare intrinsic outputs through `CHECK_EXP_MINMAX`.

## Dependencies
- Direct includes: math.h, limits.h, stdbool.h, float.h, avx512f-helper.h.
- The AVX10 cases depend on modern `<immintrin.h>` / `<x86intrin.h>` definitions and on the backend recognizing AVX10.1 or AVX10.2 instruction forms.

## Integration points
- The header is shared infrastructure for multiple AVX10 tests in `gcc.target/i386`, so changes here ripple across many otherwise independent regressions.

## Risks
- The min/max helper encodes many IEEE edge cases in macros, making it easy to introduce subtle reference-model bugs that would invalidate many downstream tests at once.

## Test/build signals
- File variant: header.
- Runtime signal: the test fails by calling `abort()` on mismatched results.
