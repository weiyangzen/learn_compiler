# Research: sources/gcc/gcc/config/i386/avx512bmmvlintrin.h

## Purpose
This header extends AVX-512 BMM support to AVX-512VL widths. It exposes 256-bit boolean matrix multiply accumulate intrinsics and 128-bit / 256-bit byte bit-reversal intrinsics.

## Important APIs/Data Structures
- Public APIs include:
- `_mm256_bmacor16x16x16`
- `_mm256_bmacxor16x16x16`
- `_mm128_bitrev_epi8`, `_mm128_mask_bitrev_epi8`, `_mm128_maskz_bitrev_epi8`
- `_mm256_bitrev_epi8`, `_mm256_mask_bitrev_epi8`, `_mm256_maskz_bitrev_epi8`
- The API uses `__m256i`, `__m128i`, `__mmask32`, and `__mmask16`.
- Lowering is direct to `__builtin_ia32_vbmacor16x16x16_v16hi`, `__builtin_ia32_vbmacxor16x16x16_v16hi`, `__builtin_ia32_vbitrevb128_mask`, and `__builtin_ia32_vbitrevb256_mask`.

## Control Flow
The structure matches other VL companion headers. It conditionally enables `avx512bmm,avx512vl`, then defines thin wrappers that:
1. Cast public vector types to builtin vector forms.
2. Supply passthrough, zero, or undefined vectors depending on maskedness.
3. Return the builtin result in the public type.

There is no higher-level algorithmic logic; the only branching is the semantic distinction across unmasked, `mask`, and `maskz` entry points.

## Dependencies
- Requires both `__AVX512BMM__` and `__AVX512VL__`, or temporary target enabling via pragmas.
- Must participate in the `<immintrin.h>` include stack to access core vector types and helpers like `_mm_setzero_si128`, `_mm_undefined_si128`, `_mm256_setzero_si256`, and `_mm256_undefined_si256`.
- Depends on backend support for the narrow-width BMM and bit-reversal builtins.

## Integration Points
This file complements the full-width BMM header by enabling narrower dispatch targets. Libraries that multiversion on register width can pair it with `avx512bmmintrin.h` to offer the same BMM functionality across 128-, 256-, and 512-bit code paths where applicable.

## Risks
- The 128-bit API names use `_mm128_*` rather than the more common `_mm_*` convention, making them easier to overlook or misuse in downstream code.
- As with the full-width header, masked bit-reversal semantics depend on correct inactive-lane passthrough selection, so helper misuse would silently affect results.
- Since the VL header shares semantics with the full-width one but uses different builtins, tests must cover both widths rather than assuming one proves the other.

## Test/Build Signals
- Build gating explicitly combines `avx512bmm` with `avx512vl`.
- The mixture of 128-bit and 256-bit wrappers means codegen tests should check both builtin suffixes and both mask sizes.
- The use of undefined and zero helper vectors in unmasked and `maskz` variants is a clear semantic target for regression tests.
