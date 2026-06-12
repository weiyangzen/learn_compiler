# Chunk Research: chunk_1e28b9499359_0005

Source: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs` lines 19936-25226.

## Scope

This chunk is a dense block of public x86 AVX-512 intrinsic wrappers. It continues a rotate-right immediate family at the beginning, then covers immediate and variable shifts, variable rotates, single-source permutes, variable-index permutes, two-source permutes, and the beginning of shuffle helpers. Most APIs are exposed as stable Rust intrinsics for `stdarch_x86_avx512` since 1.89, with `#[target_feature(enable = "avx512f")]` for 512-bit-only forms and `#[target_feature(enable = "avx512f,avx512vl")]` for 128-bit/256-bit forms.

## APIs Covered

### Rotate And Shift Families

- Lines 19936-20011 finish 64-bit immediate rotate-right wrappers for 256-bit and 128-bit vectors: `_mm256_ror_epi64`, `_mm256_mask_ror_epi64`, `_mm256_maskz_ror_epi64`, `_mm_ror_epi64`, `_mm_mask_ror_epi64`, and `_mm_maskz_ror_epi64`. These are `const fn` wrappers over the variable rotate-right helpers with the immediate splatted via `_mm256_set1_epi64x` or `_mm_set1_epi64x`.
- Lines 20025-20636 implement immediate logical shifts for 32-bit and 64-bit lanes: `_mm512_slli_epi32`, `_mm512_srli_epi32`, `_mm512_slli_epi64`, `_mm512_srli_epi64`, plus masked and zero-masked 512/256/128-bit variants. The 256-bit and 128-bit base unmasked forms are not defined in this slice; only their masked AVX-512VL wrappers are present.
- Lines 20655-21233 implement scalar-count logical and arithmetic shifts where `count` is passed as `__m128i`: `_mm512_sll_epi32`, `_mm512_srl_epi32`, `_mm512_sll_epi64`, `_mm512_srl_epi64`, `_mm512_sra_epi32`, `_mm512_sra_epi64`, and many mask/maskz variants for 512/256/128-bit widths. Some lower-width base helpers are cross-chunk dependencies.
- Lines 21249-21520 implement immediate arithmetic right shifts for 32-bit and 64-bit signed lanes: `_mm512_srai_epi32`, `_mm512_srai_epi64`, `_mm256_srai_epi64`, `_mm_srai_epi64`, and masked variants. The lower-width 32-bit unmasked `_mm256_srai_epi32` and `_mm_srai_epi32` are referenced but not defined here.
- Lines 21536-21789 implement per-lane variable arithmetic right shifts: `_mm512_srav_epi32`, `_mm512_srav_epi64`, `_mm256_srav_epi64`, `_mm_srav_epi64`, and mask/maskz variants. The 256/128-bit 32-bit base helpers are outside this chunk.
- Lines 21804-22384 implement per-lane rotate-left and rotate-right families for 32-bit and 64-bit lanes: `_mm*_rolv_epi32`, `_mm*_rorv_epi32`, `_mm*_rolv_epi64`, and `_mm*_rorv_epi64`, with mask and maskz forms.
- Lines 22399-22855 implement per-lane variable logical shifts: `_mm512_sllv_epi32`, `_mm512_srlv_epi32`, `_mm512_sllv_epi64`, `_mm512_srlv_epi64`, plus 512/256/128-bit mask and maskz variants. Lower-width unmasked base helpers are cross-chunk dependencies.

### Permute And Shuffle Families

- Lines 22870-23118 implement lane-local immediate permutes for floating-point elements: `_mm512_permute_ps`, `_mm512_permute_pd`, and 512/256/128-bit mask/maskz variants. Lower-width base permutes are referenced for masked AVX-512VL wrappers.
- Lines 23135-23376 implement immediate permutex forms for 64-bit integer and double lanes: `_mm512_permutex_epi64`, `_mm256_permutex_epi64`, `_mm512_permutex_pd`, `_mm256_permutex_pd`, plus mask/maskz wrappers.
- Lines 23391-23597 implement `permutevar` compatibility APIs for 512-bit integer, single, and double data, plus masked lower-width floating variants. These wrap explicit LLVM/arch intrinsics such as `vpermd`, `vpermilps`, and `vpermilpd`, or delegate to lower-width base helpers.
- Lines 23611-23929 implement `permutexvar` APIs for 32-bit and 64-bit integer, single, and double data. The 512-bit forms call `vpermd`, `vpermq`, `vpermps`, or `vpermpd`; the 256-bit `epi32` and `ps` forms delegate to AVX2-style `_mm256_permutevar8x32_*` helpers.
- Lines 23943-24630 implement two-source `permutex2var` APIs for 32-bit/64-bit integer, single, and double data across 512/256/128-bit widths. Each type family has unmasked, mask, maskz, and mask2 variants.
- Lines 24647-25224 implement the start of immediate shuffle APIs: `_mm512_shuffle_epi32` and masked 512/256/128 variants, `_mm512_shuffle_ps` and masked 512/256/128 variants, `_mm512_shuffle_pd` and masked 512/256/128 variants, `_mm512_shuffle_i32x4` and masked 512-bit variants, and `_mm256_shuffle_i32x4`. The chunk ends immediately before the documentation and implementation for `_mm256_mask_shuffle_i32x4`.

## Control Flow And Implementation Patterns

- Most functions are thin wrappers with a single unsafe block that converts public vector newtypes into portable SIMD lane vectors via `.as_*x*()`, computes the operation, then returns via `transmute(...)` or `.as_m*()`.
- Masked variants compute the full operation first, then use `simd_select_bitmask(k, computed, passthrough)`; writemask forms use `src` or, for `mask_permutex2var`, `a` as the passthrough. Zero-mask forms use the corresponding vector `ZERO`.
- Immediate logical shifts guard overshifts explicitly. For 32-bit lanes, `IMM8 >= 32` returns zero. For 64-bit lanes, `IMM8 >= 64` returns zero. Masked logical shifts use a zero computed vector in the overshift case before selecting with the source.
- Immediate arithmetic right shifts clamp the shift amount with `IMM8.min(31)` or `IMM8.min(63)` so overshifts preserve sign-fill semantics rather than zeroing.
- Per-lane logical variable shifts build a `no_overflow` mask by comparing count lanes against `u32::BITS` or `u64::BITS`; invalid counts are replaced with zero for the shift operation and then selected to zero in the final result.
- Per-lane arithmetic variable shifts also build `no_overflow`, but invalid counts are replaced with the maximum legal arithmetic shift count (`31` or `63`) to produce all sign bits.
- Variable rotates use `simd_funnel_shl` or `simd_funnel_shr` with the same vector as both funnel inputs, and mask the rotate count with `31` for 32-bit lanes or `63` for 64-bit lanes.
- Immediate permutes and shuffles use `simd_shuffle!` with explicit compile-time index arrays derived from `MASK`. Lane-local variants add offsets for each 128-bit or 256-bit lane. Two-input shuffles add the second vector's lane base offset when choosing from `b`.
- Two-source `permutex2var` mask2 variants are special: their passthrough value is the `idx` vector interpreted as the destination element type. Floating-point mask2 forms cast integer index vectors to float vectors before selection.

## State And Data

- No persistent state, globals, heap allocation, or mutation appears in this chunk.
- The important transient state is lane-typed SIMD values (`u32x16`, `i64x4`, `f32x8`, etc.), boolean/bitmask vectors such as `no_overflow`, computed operation results, and passthrough vectors used by mask selection.
- Public mask arguments are `__mmask16` for 16-lane 32-bit 512-bit operations and `__mmask8` for 8-lane 64-bit 512-bit operations and most 128/256-bit AVX-512VL forms.
- Const generic immediates are constrained with `static_assert_uimm_bits!`; most immediate controls require 8 bits, while some lower-width `permute_pd` forms require 4 or 2 bits.

## Dependencies

- Local vector wrapper types and mask types: `__m512i`, `__m256i`, `__m128i`, `__m512`, `__m256`, `__m128`, `__m512d`, `__m256d`, `__m128d`, `__mmask16`, and `__mmask8`.
- Portable SIMD lane types and helpers: `i32x16`, `u32x8`, `i64x2`, `f32x16`, `f64x8`, `simd_shl`, `simd_shr`, `simd_and`, `simd_lt`, `simd_select`, `simd_select_bitmask`, `simd_funnel_shl`, `simd_funnel_shr`, and `simd_shuffle!`.
- Architecture intrinsics used directly include `vpslld`, `vpsrld`, `vpsllq`, `vpsrlq`, `vpsrad`, `vpsraq` and width-suffixed variants, `vpermd`, `vpermq`, `vpermps`, `vpermpd`, `vpermilps`, `vpermilpd`, and the `vpermi2*` family.
- Lower-width or prior-chunk helpers referenced include `_mm256_sll_epi32`, `_mm_sll_epi32`, `_mm256_srl_epi32`, `_mm_srl_epi32`, `_mm256_sll_epi64`, `_mm_sll_epi64`, `_mm256_srl_epi64`, `_mm_srl_epi64`, `_mm256_sra_epi32`, `_mm_sra_epi32`, `_mm256_srav_epi32`, `_mm_srav_epi32`, `_mm256_sllv_epi32`, `_mm_sllv_epi32`, `_mm256_srlv_epi32`, `_mm_srlv_epi32`, `_mm256_sllv_epi64`, `_mm_sllv_epi64`, `_mm256_srlv_epi64`, `_mm_srlv_epi64`, lower-width `_mm*_permute_*`, `_mm*_shuffle_*`, and AVX2-style `_mm256_permutevar8x32_*`.
- Cross-type cast helpers used by floating mask2 forms include `_mm512_castsi512_ps`, `_mm256_castsi256_ps`, `_mm_castsi128_ps`, `_mm512_castsi512_pd`, `_mm256_castsi256_pd`, and `_mm_castsi128_pd`.

## Risks And Review Notes

- The code is highly repetitive, so copy/paste errors are the dominant risk: wrong lane width, wrong mask type, wrong passthrough vector, or wrong signedness can silently change semantics.
- Several `#[cfg_attr(test, assert_instr(...))]` comments note expected instruction-name mismatches, such as `vperm` where the intended mnemonic is `vpermq`, `vpermpd`, `vpermd`, `vpermi2*`, `vpermt2*`, or `vpshufd`. These appear intentional workarounds or test limitations, but they are worth preserving during refactors.
- The initial immediate rotate-right `epi64` wrappers have `assert_instr(vprolq, IMM8 = 15)` even though the public API is rotate-right. That may be due to immediate encoding equivalence, LLVM canonicalization, or a stale annotation; it should be verified before changing.
- Logical and arithmetic overshift handling differs by design. Logical immediate and variable shifts zero invalid counts; arithmetic shifts clamp to sign-propagating maximum counts. Any shared abstraction must preserve this distinction.
- Some mask2 `permutex2var` floating variants reinterpret `idx` bits as floating-point passthrough values. This is not a numeric conversion and should remain a bitcast-style operation.
- Many wrappers are `const fn` and carry `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`; direct calls to target intrinsics are not always const-compatible, so replacing portable SIMD implementations with architecture intrinsics could regress const evaluation.
- Public const generic ordering is controlled by `#[rustc_legacy_const_generics(...)]`; changing parameter order or indices would be an API compatibility hazard.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of the immediate 64-bit rotate-right family. The likely `_mm512_ror_epi64` and its 512-bit masked variants are before line 19936.
- Many lower-width unmasked base helpers used by mask/maskz wrappers are defined outside this chunk, especially `_mm256_*` and `_mm_*` base forms for shifts, arithmetic shifts, variable shifts, permutes, and shuffles.
- The chunk ends at line 25226 in the documentation for `_mm256_mask_shuffle_i32x4`; its implementation and subsequent maskz/lower-width shuffle-i32x4 APIs continue in the next chunk.
- Instruction assertion comments mention known mismatches between LLVM emission and Intel mnemonic names. The authoritative test behavior and whether these comments are still current depend on surrounding test infrastructure outside this range.
