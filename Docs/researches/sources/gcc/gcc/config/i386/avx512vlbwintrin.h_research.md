# Research: sources/gcc/gcc/config/i386/avx512vlbwintrin.h

## Purpose

This header exposes GCC's AVX-512VL+AVX-512BW intrinsic layer for 128-bit and 256-bit byte/word operations. It is a wrapper header, not an algorithmic implementation unit: it maps user-facing intrinsics onto GCC x86 builtins, provides a few helper vector typedefs for unaligned byte/word loads and stores, and fills gaps with macro-based convenience helpers such as masked compares and horizontal reductions.

## Important APIs/Data Structures

- Feature gating:
  - Requires inclusion through `<immintrin.h>`.
  - Auto-enables `avx512vl,avx512bw` with `#pragma GCC target(...)` when the translation unit was not already compiled with those features.
- Internal vector typedefs:
  - `__v16hi_u`, `__v8hi_u`, `__v32qi_u`, `__v16qi_u`.
  - These are byte- and word-lane vector aliases marked `__may_alias__` and `__aligned__(1)` so unaligned loads/stores can be expressed through direct dereference.
- Representative intrinsic families:
  - Constant construction: `_mm_avx512_set1_epi16`, `_mm256_avx512_set_epi8`, `_mm256_avx512_set1_epi32`.
  - Byte/word min/max: `_mm_avx512_max_epi16`, `_mm256_avx512_min_epu16`, `_mm_avx512_max_epu8`.
  - Masked moves and memory access: `_mm256_mask_mov_epi8`, `_mm_mask_storeu_epi8`, `_mm256_mask_loadu_epi16`, `_mm_storeu_epi16`.
  - Blend, shuffle, permute, pack/unpack, and align helpers across 128-bit and 256-bit widths.
  - Arithmetic families on 8-bit and 16-bit lanes: add/sub, saturating add/sub, average, multiply-high/low, multiply-add, absolute value, SAD-style helpers.
  - Compare-mask families:
    - Generic macros such as `_mm256_cmp_epi16_mask(X, Y, P)` and `_mm256_mask_cmp_epu8_mask(M, X, Y, P)`.
    - Named wrappers such as `_mm256_cmpeq_epi16_mask`, `_mm_cmplt_epu8_mask`, `_mm256_mask_cmpge_epi16_mask`.
  - Narrowing/widening conversions:
    - `_mm256_cvtepi16_epi8`, `_mm256_cvtsepi16_epi8`, `_mm256_cvtepu8_epi16`, plus masked store variants.
  - Horizontal masked reductions:
    - `_mm_mask_reduce_add_epi16`, `_mm256_mask_reduce_max_epu16`, `_mm_mask_reduce_min_epi8`, `_mm256_mask_reduce_or_epi8`.
- Reduction support macros:
  - `_MM256_AVX512_REDUCE_OPERATOR_BASIC_EPI16`
  - `_MM256_AVX512_REDUCE_OPERATOR_MAX_MIN_EP16`
  - `_MM256_AVX512_REDUCE_OPERATOR_BASIC_EPI8`
  - `_MM256_AVX512_REDUCE_OPERATOR_MAX_MIN_EP8`
  - 128-bit counterparts are used later in the file as well.

## Control Flow

The file follows a repeated wrapper pattern rather than complex branching:

1. It validates inclusion discipline and feature availability.
2. It defines unaligned helper vector types.
3. It exposes inline wrappers that cast intrinsic arguments to GCC vector types and forward to `__builtin_ia32_*` entry points.
4. For some immediate-sensitive APIs, it uses `__OPTIMIZE__` to choose between inline functions and macro fallbacks, preserving direct builtin expansion in non-optimized builds.
5. For reductions, it applies a mask first, seeds inactive lanes with neutral or sentinel values, then collapses lanes via `__builtin_shufflevector` and repeated elementwise operations until lane 0 holds the result.
6. At the end, if the header enabled AVX-512VL/BW locally, it restores the prior target state with `#pragma GCC pop_options`.

The only nontrivial internal logic is in the reduction helpers. Those macros encode the reduction tree explicitly: split 256-bit vectors into 128-bit halves where needed, combine halves, shuffle upper subsets downward, apply the chosen operator, and return the scalar from element 0.

## Dependencies

- Direct include contract: `<immintrin.h>`.
- ISA requirements: AVX-512VL and AVX-512BW.
- Type dependencies supplied elsewhere in the intrinsic stack:
  - `__m128i`, `__m256i`, `__m128`, `__m256`, `__m128d`, `__m256d`
  - `__mmask8`, `__mmask16`, `__mmask32`
- Helper intrinsics defined in adjacent headers:
  - `_mm_avx512_setzero_si128`, `_mm256_avx512_setzero_si256`
  - `_mm_avx512_set_epi16`, `_mm_avx512_set_epi8`
  - undefined/setzero helpers used by some wrappers
- GCC frontend/backend builtins:
  - `__builtin_ia32_*` for every hardware operation
  - `__builtin_shufflevector` for synthesized reductions

## Integration Points

- User code reaches this file indirectly through `<immintrin.h>`.
- GCC's x86 builtin layer is the real execution boundary; these wrappers mainly normalize signatures, masks, and return types.
- The file integrates with neighboring AVX/AVX-512 headers by reusing shared constructors, zero initializers, and vector typedef conventions.
- Masked APIs are designed to compose with AVX-512 mask registers and with code generation paths that already use `__mmask*` values from other headers.
- The `_avx512_`-prefixed helper names suggest compatibility glue for VL/BW forms that may be shared across GCC's intrinsic header stack rather than pure Intel header spelling.

## Risks

- The header is very macro-heavy, especially around compare and reduction helpers. That increases the chance of confusing diagnostics and side effects if callers pass expressions with unusual types.
- Immediate-control operations are partly expressed as macros in non-optimized builds, so misuse of non-constant immediates is likely to surface as builtin-level compile errors instead of friendlier wrapper diagnostics.
- Reduction helpers depend on carefully chosen neutral/sentinel seeds:
  - `0` for additive/or-style masked-off lanes,
  - `1` for multiplication,
  - `-1` for bitwise-and or unsigned-min setup,
  - signed min/max sentinels such as `-32768`, `32767`, `-128`, `127`.
  A wrong seed would silently change semantics.
- Unaligned loads/stores are implemented through aliasing typedefs and direct dereference in some cases. That is intentional here, but it tightly couples correctness to GCC's vector type semantics.
- This file is large and repetitive, so copy/paste drift between 128-bit and 256-bit variants is a maintenance risk.

## Test/Build Signals

- The file itself contains no tests or build rules.
- Visible build-time signals in the header:
  - hard error if included directly instead of through `<immintrin.h>`,
  - per-header target push/pop when AVX-512VL/BW is not already enabled,
  - use of `__always_inline__` and `__artificial__` on nearly all wrappers,
  - `__OPTIMIZE__` branches for some immediate-based helpers,
  - exhaustive mask-width specialization (`__mmask8`, `__mmask16`, `__mmask32`) matching lane counts.
- Practical validation for this header is compile-time:
  - successful parsing and inlining of the wrappers,
  - correct lowering of `__builtin_ia32_*` operations by the x86 backend,
  - correct codegen for masked byte/word operations and reduction helpers.
