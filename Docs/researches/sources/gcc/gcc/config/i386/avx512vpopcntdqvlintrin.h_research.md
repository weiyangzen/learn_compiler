# Research: sources/gcc/gcc/config/i386/avx512vpopcntdqvlintrin.h

## Purpose
Exposes AVX-512 VPOPCNTDQ intrinsics for 128-bit and 256-bit vectors when AVX-512VL is available, mirroring the 512-bit popcount API at smaller widths.

## Important APIs/Data Structures
- `_mm_popcnt_epi32`, `_mm256_popcnt_epi32`
- `_mm_popcnt_epi64`, `_mm256_popcnt_epi64`
- Masked and mask-zero variants
- Zero helpers `_mm_avx512_setzero_si128()` and `_mm256_avx512_setzero_si256()`

## Control Flow
The header enables `avx512vpopcntdq,avx512vl` when necessary, then forwards each intrinsic to the matching builtin for `v4si`, `v8si`, `v2di`, or `v4di`. Mask-zero variants substitute explicit zero vectors as merge operands.

## Dependencies
Depends on `<immintrin.h>`, AVX-512VL vector helpers, and builtin definitions for narrow VPOPCNTDQ forms.

## Integration Points
This header is used by width-generic vector code that wants the same popcount API family across 128, 256, and 512-bit vectors. It shares mask conventions with other AVX-512VL headers.

## Risks
The 128-bit and 256-bit 32-bit-lane forms still take `__mmask16`, which can be non-obvious. It also depends on helper zero constructors defined outside this file, so include ordering through `<immintrin.h>` matters.

## Test/Build Signals
Good coverage includes all width combinations, both lane sizes, and both mask styles. Assembly should show the VL encodings rather than widened vector sequences.
