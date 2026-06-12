# Research: sources/gcc/gcc/config/i386/avx512dqintrin.h

## Purpose
This header implements GCC's AVX-512DQ intrinsic surface. It spans several domains: small mask-register operations for 8-bit and 16-bit predicates, scalar and full-width range/reduce/fpclass floating-point helpers, 64-bit integer and floating-point conversion APIs with explicit rounding control, lane extraction/insertion helpers, broadcasts from smaller vectors, vector logical operations, and movement between mask registers and vector registers.

## Important APIs/Data Structures
- The header operates on existing `__mmask8`, `__mmask16`, `__m128`, `__m128d`, `__m256`, `__m256i`, `__m512`, `__m512d`, and `__m512i` types supplied by the surrounding intrinsic stack.
- Predicate-register utility APIs include `_ktest_*`, `_kortest_*`, `_kadd_mask8`, `_kadd_mask16`, `_cvtmask8_u32`, `_cvtu32_mask8`, `_load_mask8`, `_store_mask8`, `_knot_mask8`, `_kor_mask8`, `_kxnor_mask8`, `_kxor_mask8`, `_kand_mask8`, `_kandn_mask8`, and shift helpers for 8-bit masks.
- Scalar floating-point helper families:
  - `_mm_reduce_sd`, `_mm_reduce_ss` and their mask/maskz/round variants
  - `_mm_range_sd`, `_mm_range_ss` and their mask/maskz/round variants
  - `_mm_fpclass_sd_mask`, `_mm_fpclass_ss_mask` and masked forms
- Full-width floating/vector helpers:
  - `_mm512_range_pd`, `_mm512_range_ps` and round/masked variants
  - `_mm512_reduce_pd`, `_mm512_reduce_ps` and round/masked variants
  - `_mm512_fpclass_pd_mask`, `_mm512_fpclass_ps_mask` and masked forms
  - Logical operations such as `_mm512_xor_pd`, `_mm512_or_ps`, `_mm512_and_pd`, and `_mm512_andnot_ps`
- Broadcast and lane-construction helpers include `_mm512_broadcast_f64x2`, `_mm512_broadcast_i64x2`, `_mm512_broadcast_f32x2`, `_mm512_broadcast_i32x2`, `_mm512_broadcast_f32x8`, and `_mm512_broadcast_i32x8`, all with mask and maskz variants.
- Conversion APIs are a major portion of the file. They cover truncating and non-truncating conversions between packed `pd`/`ps` values and signed/unsigned 64-bit integer vectors, plus reverse conversions from integer vectors to `ps`/`pd`, with both default-rounding and explicit-rounding entry points.
- Lane extraction and insertion helpers include `_mm512_extractf32x8_ps`, `_mm512_extractf64x2_pd`, `_mm512_extracti32x8_epi32`, `_mm512_extracti64x2_epi64`, `_mm512_insertf32x8`, `_mm512_insertf64x2`, `_mm512_inserti32x8`, and `_mm512_inserti64x2`.

## Control Flow
- The header starts with the standard direct-inclusion guard and then conditionally enables `avx512dq` using `#pragma GCC push_options` plus `#pragma GCC target("avx512dq")`.
- Most functionality is exposed as `extern __inline` wrappers that perform type casts and forward to one backend builtin. As in other intrinsic headers, unmasked forms generally use all-ones masks, mask-zero forms use explicit zero vectors, and merge forms use caller-supplied passthrough operands.
- There are two distinct `__OPTIMIZE__` split regions.
  - Early in the file, scalar reduce/range/fpclass and small mask-shift helpers become macros in non-optimized builds.
  - Late in the file, explicit-rounding conversions, vector reduce/range helpers, extraction/insertion helpers, and fpclass wrappers also switch to macro forms when `__OPTIMIZE__` is absent.
- Macro fallbacks preserve immediate and rounding arguments as direct builtin operands. This matters because many of these intrinsics require compile-time immediates or exact builtin constant handling.
- Default-range APIs hardcode `_MM_FROUND_CUR_DIRECTION` while the `*_round_*` variants expose an explicit rounding argument. That split is part of the API contract embodied by the wrapper logic.
- The file closes by restoring prior target options if it introduced the `avx512dq` override itself.

## Dependencies
- Depends on prior inclusion through `<immintrin.h>` for vector types, zero/undefined constructors such as `_mm512_setzero_ps()`, `_mm512_setzero_pd()`, `_mm512_setzero_si512()`, `_mm256_setzero_ps()`, `_mm256_setzero_si256()`, `_mm_setzero_pd()`, and `_mm_setzero_si128()`, and macros like `_MM_FROUND_CUR_DIRECTION`.
- Depends on a wide range of GCC backend builtins for floating-point class tests, range/reduce semantics, conversions, extraction/insertion, mask operations, and logical instructions.
- Uses GCC-only language features: target pragmas, GNU inline attributes, vector casts, and optimization-dependent macro substitution.

## Integration Points
- Acts as the AVX-512DQ specialization layer in the x86 intrinsic header stack and complements other AVX-512 headers that define the base vector types and helper constructors.
- Connects scalar SSE-style APIs (`_mm_*`) with AVX-512 masking semantics, making this header an integration boundary between older scalar vector idioms and newer AVX-512 predicate execution.
- The conversion APIs bridge floating-point vectors and 64-bit integer vectors in both directions, so this file is a key integration point for code paths that mix numeric domains under AVX-512DQ.
- Extraction and insertion helpers integrate 512-bit vectors with 256-bit and 128-bit subvector workflows, which is relevant to code that stages data between multiple SIMD widths.

## Risks
- This file is broad and mechanically repetitive, so the main maintenance risk is mismatching builtin families, mask widths, or signed-vs-unsigned conversion semantics.
- Range/reduce/fpclass APIs rely on immediate control arguments and, for non-round variants, implicit use of `_MM_FROUND_CUR_DIRECTION`; mistakes here can produce subtle semantic drift without obvious compile failures.
- The two macro fallback regions create behavior that is source-compatible but not identical from a debugging or diagnostics perspective. Bugs can appear only in one compilation mode if macros and inline forms diverge.
- Conversion wrappers are especially error-prone because they combine source width, destination width, signedness, truncation policy, passthrough vectors, and optional rounding controls.
- As with the other headers, local target enabling via pragmas can hide ISA requirements from higher-level build configuration.

## Test/Build Signals
- Direct inclusion causes an immediate compile failure through the top-level `#error`.
- Successful compilation requires GCC support for the `avx512dq` target pragma and all referenced `__builtin_ia32_*` conversion, range, reduce, fpclass, extraction, insertion, and mask builtins.
- The presence of extensive `__OPTIMIZE__` alternative definitions is a strong signal that both optimized and non-optimized preprocessing/compilation paths should be validated.
- Explicit rounding and immediate-heavy APIs suggest that tests should verify compile-time operand constraints as well as runtime instruction semantics, although no such tests are embedded in the file itself.
