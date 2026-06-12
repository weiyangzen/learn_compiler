# Research: sources/gcc/gcc/config/i386/avx512vpopcntdqintrin.h

## Purpose
Provides 512-bit AVX-512 VPOPCNTDQ intrinsics for vector popcount on packed 32-bit and 64-bit integers, including masked forms.

## Important APIs/Data Structures
- `_mm512_popcnt_epi32`, `_mm512_popcnt_epi64`
- `_mm512_mask_popcnt_*` and `_mm512_maskz_popcnt_*`
- `__m512i`, `__mmask16`, `__mmask8`
- Zeroing helpers via `_mm512_setzero_si512()`

## Control Flow
The header conditionally enables `avx512vpopcntdq`, then defines inline wrappers around `__builtin_ia32_vpopcountd_*` and `__builtin_ia32_vpopcountq_*`. Mask-zero forms explicitly pass a zero vector as the merge source.

## Dependencies
Requires `<immintrin.h>`, AVX-512 integer vector types, and backend support for VPOPCNTDQ builtins.

## Integration Points
This is part of GCC's intrinsic surface for code that wants lane-wise bit population counts without scalar loops. It also relies on zero-vector helpers from neighboring AVX-512 headers.

## Risks
The public names look similar to scalar `popcnt` APIs but operate lane-wise and require AVX-512 VPOPCNTDQ support. Mask width must match the lane count, not the vector byte width.

## Test/Build Signals
Compile and assembly tests should cover 32-bit and 64-bit lanes, merge-mask versus zero-mask behavior, and successful lowering to vector popcount instructions.
