# Research: sources/gcc/gcc/config/i386/movrsintrin.h

## Purpose
This header exposes the newer MOVRS instruction family, including scalar relaxed-source loads, a prefetch helper, and AVX10.2 vector masked load forms. It must be included through `immintrin.h`.

## Important APIs/Data Structures
The scalar APIs are `_m_prefetchrs`, `_movrs_i8`, `_movrs_i16`, `_movrs_i32`, and `_movrs_i64`. The vector surface includes masked and mask-zero forms such as `_mm_loadrs_epi8`, `_mm256_loadrs_epi32`, `_mm_mask_loadrs_epi64`, and related 128-bit and 256-bit variants that use `__m128i`, `__m256i`, `__mmask8`, `__mmask16`, and `__mmask32`.

## Control Flow
The header first enables the base `movrs` feature if needed, exposing the prefetch helper and x86-64 scalar loads. A second compile-time block then checks for both `__AVX10_2__` and `__MOVRS__`; if missing, it temporarily enables `avx10.2,movrs` before defining the vector masked load wrappers.

## Dependencies
It depends on `immintrin.h` for vector types and zero-initializer helpers like `_mm_setzero_si128` and `_mm256_setzero_si256`. The file also relies on many backend builtins such as `__builtin_ia32_movrssi` and `__builtin_ia32_vmovrsb256_mask`.

## Integration Points
This header is integrated into the public x86 intrinsic umbrella via `immintrin.h`. It extends both the scalar GPR-like instruction surface and the newer AVX10.2 vector intrinsic families.

## Risks
This file mixes two ISA levels, so feature coordination is the main risk: code may need plain MOVRS or the stronger AVX10.2+MOVRS combination depending on which intrinsic is used. Because the header is recent and large, missing test coverage for one vector width or mask flavor would be easy.

## Test/Build Signals
Compile tests should exercise scalar and vector inclusion paths separately, verify 128-bit versus 256-bit overload visibility, and confirm masked/mask-zero signatures. Hardware-backed runtime tests would be needed to validate actual MOVRS behavior.
