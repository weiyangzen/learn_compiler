# Research: sources/gcc/gcc/config/i386/avxifmaintrin.h

## Purpose
Defines AVX IFMA intrinsics for fused 52-bit multiply-add operations on packed unsigned 64-bit lanes in 128-bit and 256-bit vectors.

## Important APIs/Data Structures
- `_mm_madd52lo_avx_epu64`, `_mm_madd52hi_avx_epu64`
- `_mm256_madd52lo_avx_epu64`, `_mm256_madd52hi_avx_epu64`
- `__m128i`, `__m256i`, internal `__v2di`/`__v4di`
- Feature gate: `#pragma GCC target("avxifma")`

## Control Flow
If `__AVXIFMA__` is not defined, the header temporarily enables the target. Each intrinsic is an inline wrapper around one builtin that selects either the low or high 52-bit multiply-add form and returns the updated accumulator vector.

## Dependencies
Requires `<immintrin.h>` for vector types and the backend builtins `__builtin_ia32_vpmadd52*`.

## Integration Points
The API is relevant for big-integer and finite-field arithmetic code that wants IFMA instructions through standard intrinsic names. Backend instruction selection must preserve the lo/hi semantic split.

## Risks
The operations are specialized and easy to misuse if callers assume full 64-bit multiplication semantics. There is no masked form here, so generic AVX-512 style wrappers do not apply.

## Test/Build Signals
Compile tests should verify both widths and both hi/lo forms. Assembly inspection should confirm `vpmadd52luq` and `vpmadd52huq` generation rather than scalar expansion.
