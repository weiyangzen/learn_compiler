# Research: sources/gcc/gcc/config/i386/avx512vbmi2vlintrin.h

## Purpose
This header extends the AVX-512 VBMI2 intrinsic set to AVX-512VL widths. It provides 128-bit and 256-bit compress/expand helpers and the same immediate and variable double-shift families available in the 512-bit VBMI2 header.

## Important APIs and Data Structures
- Uses `__m128i`, `__m256i`, and lane-width-specific masks: `__mmask32`, `__mmask16`, and `__mmask8`.
- Compress/expand coverage includes epi8 and epi16 forms, masked compress stores, masked expand loads, and both merge-mask and mask-zero results for 128-bit and 256-bit vectors.
- Immediate double-shift families provide `_mm{,256}_{shrdi,shldi}_epi16/32/64` plus masked and mask-zero variants.
- Variable double-shift families provide `_mm{,256}_{shrdv,shldv}_epi16/32/64` with corresponding masked forms.
- The file finishes by adding 256-bit epi8 compress/expand forms that are not present in the opening block.

## Control Flow
- The header rejects direct inclusion and conditionally enables `avx512vbmi2,avx512vl` with a pushed target pragma.
- Like the 512-bit header, immediate-count shift intrinsics switch between inline definitions under `__OPTIMIZE__` and macro definitions otherwise.
- Non-shift operations are straightforward inline wrappers over `__builtin_ia32_compress*`, `expand*`, `expandload*`, `vpshrd*`, `vpshld*`, `vpshrdv*`, and `vpshldv*` builtins using 128-bit or 256-bit vector carrier types.

## Dependencies
- Depends on AVX-512VL and AVX-512VBMI2 feature support, or on the per-header pragma target fallback.
- Requires the surrounding x86 intrinsic stack from `<immintrin.h>`, including zero-vector helpers such as `_mm_avx512_setzero_si128()` and `_mm256_avx512_setzero_si256()`.
- Depends heavily on GCC backend builtin definitions for the smaller-width VBMI2 instruction forms.

## Integration Points
- This is the practical consumer-facing header for codebases that want VBMI2 semantics without moving to full 512-bit registers.
- It aligns with Intel naming and therefore sits on the portability boundary for SIMD libraries, codecs, parsers, and bit-manipulation kernels.
- It mirrors the 512-bit header closely, which makes it part of a width-scaled intrinsic family rather than an isolated API.

## Risks
- The file is large and repetitive, so copy/paste mistakes between 128-bit and 256-bit forms are a realistic maintenance hazard.
- The `__OPTIMIZE__` dual path means macro-only issues may appear in debug builds even when optimized builds are clean.
- Byte and halfword compress/expand operations use different mask widths, which is a common source of consumer mistakes and test gaps.
- The comment on the disable macro guard references `__AVX512VBMIVL__`, not `VBMI2VL`; it is harmless because it is only a comment, but it shows the file was derived from a sibling header and should be maintained carefully.

## Test/Build Signals
- Direct include must fail, confirming the normal include path is `<immintrin.h>`.
- Feature gating is visible through `#pragma GCC target("avx512vbmi2,avx512vl")`.
- A meaningful build matrix should compile both 128-bit and 256-bit shift/compress APIs under optimized and non-optimized builds to exercise both the inline and macro branches.
