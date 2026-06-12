# Research: sources/gcc/gcc/config/i386/avx512vbmivlintrin.h

## Purpose
This header brings AVX-512 VBMI byte-permutation and multishift operations to AVX-512VL widths. It mirrors the 512-bit VBMI API for 128-bit and 256-bit vectors.

## Important APIs and Data Structures
- Uses `__m128i`, `__m256i`, `__mmask16`, and `__mmask32`.
- Multishift coverage includes `_mm_multishift_epi64_epi8`, `_mm256_multishift_epi64_epi8`, and masked/mask-zero variants using `vpmultishiftqb128/256` builtins.
- Byte permutation coverage includes `_mm{,256}_permutexvar_epi8` and masked variants using `permvarqi128/256` builtins.
- Two-source permutation coverage includes `_mm{,256}_permutex2var_epi8`, `_mm{,256}_mask_permutex2var_epi8`, `_mm{,256}_mask2_permutex2var_epi8`, and `_mm{,256}_maskz_permutex2var_epi8`.

## Control Flow
- The header requires `<immintrin.h>` and pushes `#pragma GCC target("avx512vbmi,avx512vl")` when the current translation unit lacks the necessary feature macros.
- Each intrinsic is an inline wrapper that forwards operands into the relevant builtin and supplies either merge, zero, or undefined vectors as required.
- The control flow is uniform across widths: only vector carrier type and mask width change between the 128-bit and 256-bit families.

## Dependencies
- Depends on AVX-512VL and AVX-512VBMI feature availability, plus GCC backend builtin support for 128-bit and 256-bit VBMI operations.
- Depends on `<immintrin.h>` for type definitions and helper zero/undefined intrinsics such as `_mm_avx512_setzero_si128()` and `_mm256_avx512_undefined_si256()`.

## Integration Points
- This header is the width-scaled sibling of `avx512vbmiintrin.h` and provides the forms most general-purpose SIMD code will use.
- It fits into libraries that need fine-grained byte permutation but want to stay on XMM/YMM registers for portability, code size, or register pressure reasons.
- Like the other intrinsic headers, it is only a naming and signature layer over GCC backend builtins.

## Risks
- The `mask_permutex2var` and `mask2_permutex2var` families are easy to confuse because the merge source changes position and builtin family.
- The file relies on helper intrinsics with `avx512` in their names even for 128-bit and 256-bit zero/undefined vectors; that is expected in GCC's internal naming scheme, but it is a point of reader confusion.
- Since the wrappers are repetitive, maintenance errors can slip in as width-specific copy/paste issues.

## Test/Build Signals
- Direct include must fail.
- Feature gating is visible through the paired `__AVX512VBMI__` and `__AVX512VL__` check plus the target pragma fallback.
- Compile tests should cover both widths and the `mask`, `mask2`, and `maskz` permutation variants, because those are the most error-prone argument-ordering cases.
