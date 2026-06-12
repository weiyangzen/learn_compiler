# Chunk Research: chunk_a63d5590ce5b_0003

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`  
Line range: 9578-14625

## Scope Summary

This chunk is a large AVX-512F Rust `core_arch` intrinsic wrapper segment. It covers the tail of a fused multiply-subtract-add rounding intrinsic, then complete groups of AVX-512 floating-point arithmetic/rounding helpers, float/integer conversion helpers, integer widening helpers, truncating narrowing helpers, and saturating narrowing helpers. The requested range ends on the signature of `_mm_cvtusepi64_epi32`, so that final intrinsic body is outside this chunk.

The visible API surface contains 202 `pub fn` signatures, including 118 `pub const fn` wrappers marked with `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`. All visible wrappers are stable under `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]`, inline, and guarded by either `#[target_feature(enable = "avx512f")]` for 512-bit AVX-512F forms or `#[target_feature(enable = "avx512f,avx512vl")]` for 128/256-bit AVX-512VL forms.

## APIs And Families

The chunk exposes the following public intrinsic families:

- FMA rounding tail and negative FMA groups at lines 9578-10013: `_mm512_mask3_fmsubadd_round_pd`, `_mm512_fnmadd_round_{ps,pd}`, `_mm512_mask_fnmadd_round_{ps,pd}`, `_mm512_maskz_fnmadd_round_{ps,pd}`, `_mm512_mask3_fnmadd_round_{ps,pd}`, and analogous `_mm512_fnmsub_round_{ps,pd}` forms. These use `ROUNDING` const generics and `#[rustc_legacy_const_generics]`.
- Min/max/get exponent/roundscale/scalef/fixup/getmant groups at lines 10017-11083: `_mm512_{max,min}_round_{ps,pd}`, `_mm512_getexp_round_{ps,pd}`, `_mm512_roundscale_round_{ps,pd}`, `_mm512_scalef_round_{ps,pd}`, `_mm512_fixupimm_round_{ps,pd}`, and `_mm512_getmant_round_{ps,pd}`, with mask and maskz variants where exposed.
- Floating-point to integer and float-width conversion groups at lines 11094-11785: `cvtps_epi32`, `cvtps_epu32`, `cvtps_pd`, `cvtpslo_pd`, `cvtpd_ps`, `cvtpd_epi32`, `cvtpd_epu32`, and `cvtpd_pslo` wrappers for 512-bit base forms plus selected 256/128-bit masked AVX-512VL forms.
- Sign/zero extension families at lines 11795-12832: `cvtepi8_epi{32,64}`, `cvtepu8_epi{32,64}`, `cvtepi16_epi{32,64}`, `cvtepu16_epi{32,64}`, `cvtepi32_epi64`, and `cvtepu32_epi64`, each with full-width, mask, and maskz variants across 512/256/128-bit widths where Intel exposes them.
- Integer to floating-point conversion families at lines 12847-13290: `cvtepi32_ps`, `cvtepi32_pd`, `cvtepu32_ps`, `cvtepu32_pd`, plus `cvtepi32lo_pd` and `cvtepu32lo_pd`. These use `simd_cast` and, for low-half variants, `simd_shuffle!` to select lower lanes.
- Truncating narrowing integer conversions at lines 13300-13855: `cvtepi32_epi16`, `cvtepi32_epi8`, `cvtepi64_epi32`, `cvtepi64_epi16`, and `cvtepi64_epi8`, with full, mask, and maskz variants. Some 512/256 forms are const and implemented with `simd_cast`; some 128 or byte-narrowing forms delegate to backend `vpmov*` intrinsics and are non-const.
- Signed saturating narrowing conversions at lines 13866-14352: `cvtsepi32_epi16`, `cvtsepi32_epi8`, `cvtsepi64_epi32`, `cvtsepi64_epi16`, and `cvtsepi64_epi8`, with mask/maskz forms, implemented through `vpmovs*` backend intrinsics.
- Unsigned saturating narrowing conversions at lines 14361-14625: `cvtusepi32_epi16`, `cvtusepi32_epi8`, and the start of `cvtusepi64_epi32`. The `_mm_cvtusepi64_epi32` declaration is visible at the final line, but its implementation continues in the next chunk.

Test instruction assertions in this chunk cover `vfmsubadd`, `vfnmadd`, `vfnmsub`, `vmax*`, `vmin*`, `vgetexp*`, `vrndscale*`, `vscalef*`, `vfixupimm*`, `vgetmant*`, `vcvt*`, and `vpmov*` instruction families. These assertions are compile-time test metadata and do not affect release behavior.

## Control Flow

There is no data-dependent branching, looping, allocation, I/O, or mutable global state. Each intrinsic wrapper follows one of a small number of straight-line patterns:

1. Validate const generic immediates with macros such as `static_assert_rounding!`, `static_assert_sae!`, `static_assert_uimm_bits!`, or `static_assert_mantissas_sae!`.
2. Convert public wrapper types such as `__m512`, `__m512d`, and `__m512i` into lane vector views using helpers like `.as_f32x16()`, `.as_f64x8()`, `.as_i32x16()`, `.as_u32x8()`, or related accessors.
3. Call a lower-level LLVM/platform intrinsic wrapper, perform a portable SIMD operation such as `simd_cast`/`simd_shuffle!`, or compose a result using an existing same-family wrapper.
4. Apply mask behavior either by passing a passthrough vector and mask into a backend intrinsic or by computing an unmasked result and combining it with `simd_select_bitmask`.
5. Reinterpret the vector result back to the public intrinsic return type with `transmute` or `.as_m128()`/`.as_m128i()` conversion helpers.

Masking conventions are consistent across the chunk. `mask` forms preserve the supplied `src` vector for inactive mask lanes. `maskz` forms use a zero vector for inactive lanes. `mask3` FMA forms preserve the third FMA operand (`c`) for inactive lanes rather than the first source operand.

## State And Data Semantics

The functions are pure SIMD value transformations from the Rust caller's perspective. They do not mutate software state, but the generated machine instructions may interact with floating-point status behavior according to the instruction and rounding/SAE mode:

- `ROUNDING` const generics select AVX-512 embedded rounding or current MXCSR direction, and `static_assert_rounding!` restricts accepted values.
- `SAE` const generics control suppress-all-exceptions behavior for min/max/getexp/roundscale/fixup/getmant style wrappers, with validation through `static_assert_sae!` or `static_assert_mantissas_sae!`.
- `IMM8`, `NORM`, and `SIGN` const generics are immediate fields consumed by roundscale, fixup, and getmant operations. `getmant` combines `SIGN << 2 | NORM` before calling `vgetmant*`.
- Floating-point to integer conversion wrappers use `_MM_FROUND_CUR_DIRECTION` in the backend calls visible here, so rounding follows the current MXCSR rounding direction rather than a wrapper-specific immediate.
- Truncating narrowing wrappers intentionally discard high bits; signed and unsigned saturating wrappers clamp to the destination signed/unsigned range.

Several wrappers are safe `pub fn` even though they contain internal `unsafe` blocks. The safety boundary is the target-feature requirement encoded by `#[target_feature]`; callers must only execute them where the required CPU features are available according to Rust's target-feature rules.

## Dependencies

Visible dependencies include:

- Public x86 SIMD wrapper types and masks: `__m512`, `__m512d`, `__m512i`, `__m256`, `__m256d`, `__m256i`, `__m128`, `__m128d`, `__m128i`, `__mmask16`, and `__mmask8`.
- Portable SIMD lane vector types and constants: `f32x16`, `f64x8`, `f32x8`, `f32x4`, `f64x4`, `f64x2`, `i8x16`, `i16x16`, `i32x16`, `i32x8`, `i32x4`, `i64x8`, `i64x4`, `i64x2`, `u8x16`, `u16x16`, `u16x8`, `u32x16`, `u32x8`, `u32x4`, `u64x8`, and `u64x4`.
- Core SIMD helpers and macros: `transmute`, `simd_select_bitmask`, `simd_neg`, `simd_cast`, `simd_shuffle!`, and type accessor methods such as `.as_i32x16()` or `.as_f64x8()`.
- Immediate validation macros: `static_assert_rounding!`, `static_assert_sae!`, `static_assert_uimm_bits!`, and `static_assert_mantissas_sae!`.
- Zero constructors and cast helpers defined elsewhere in the file/module, including `_mm512_setzero_ps`, `_mm512_setzero_pd`, `_mm512_castps512_ps256`, and `_mm512_castpd512_pd256`.
- Backend intrinsics declared elsewhere, including `vfmadd132*round`, `vfmaddsubpdround`, `vmax*`, `vmin*`, `vgetexp*`, `vrndscale*`, `vscalef*`, `vfixupimm*`, `vgetmant*`, `vcvt*`, and `vpmov*` variants.
- Test-only `assert_instr` infrastructure that checks expected instruction lowering for these wrappers.

## Risks And Invariants

- The chunk begins and ends at non-semantic boundaries. The first visible item is an attribute and body for a function whose documentation and signature begin before line 9578; the last visible item is only the signature of `_mm_cvtusepi64_epi32`.
- Immediate validation is part of the API contract. Removing or weakening `static_assert_*` calls could let invalid AVX-512 immediate encodings reach backend intrinsics.
- Mask lane width must match the destination vector lane count. The code alternates between `__mmask16` for 16-lane 32-bit or byte result forms and `__mmask8` for 8-lane 64-bit, 8-lane 16-bit, or lower-width AVX-512VL forms. A wrong mask width would silently corrupt lane selection or instruction encoding.
- Mask source semantics vary by intrinsic family. Most `mask` wrappers preserve explicit `src`; FMA `mask` variants often preserve operand `a`; `mask3` variants preserve operand `c`; zero masks use typed zero vectors. Reviewers should not mechanically rewrite all masked forms to one pattern.
- Some wrappers delegate mask behavior directly to backend `vcvt*`/`vpmov*` intrinsics, while others synthesize masking with `simd_select_bitmask`. This distinction matters for instruction selection and for const-evaluable wrappers.
- The const/non-const split is deliberate. Many widening/truncating wrappers can be expressed with const-compatible `simd_cast`, but saturating and some 128-bit narrowing wrappers call backend intrinsics and remain non-const.
- Float conversion wrappers use current rounding direction and may be sensitive to MXCSR state at runtime. The Rust wrappers do not expose failure modes for out-of-range or NaN conversion behavior; semantics come from the target instruction.
- Several low-half conversion wrappers use explicit shuffles and casts. Lane index arrays are small but critical; a single wrong index would preserve type correctness while changing architectural lane semantics.
- Documentation URLs and comments mirror Intel intrinsic names, but a few generated docs in this broader file contain typos or older URL forms. Treat docs as descriptive, not as a reason to alter wrapper behavior.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `_mm512_mask3_fmsubadd_round_pd`, including its documentation, attributes before line 9578, and full signature context.
- The following chunk contains the body of `_mm_cvtusepi64_epi32` and the remaining unsigned saturating conversion family after `_mm256_maskz_cvtusepi64_epi32`.
- Definitions of SIMD types, masks, consts such as `_MM_FROUND_CUR_DIRECTION`, target-feature module imports, validation macros, and backend extern intrinsic declarations are outside this line range.
- Neighboring chunks are needed to place these APIs in the complete `avx512f.rs` ordering, especially the FMA family before line 9578 and the rest of the `vpmovus*` saturation wrappers after line 14625.
- Any merged per-file report should reconcile repeated wrapper patterns across chunks so the many `mask`/`maskz` variants are treated as systematic API families rather than unrelated functions.
