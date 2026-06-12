# Chunk Research: chunk_b10114469ba4_0003

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512fp16.rs`
Line range: 10425-15784

## Scope

This chunk is a dense block of Rust `core_arch` x86 AVX-512 FP16 intrinsic wrappers. It begins in the documentation for `_mm_mask_roundscale_round_sh`, after the unmasked `roundscale_round_sh` form has already been defined in the previous chunk, and ends at the body of `_mm512_cvttph_epu64`, which calls a masked helper defined after the requested line range.

The visible API surface covers:

- The tail of scalar half `roundscale` with explicit rounding/SAE: `_mm_mask_roundscale_round_sh` and `_mm_maskz_roundscale_round_sh`.
- Packed and scalar half `scalef`: 128/256/512 packed `_mm*_scalef_ph`, 512-bit rounded `_mm512_*_scalef_round_ph`, scalar `_mm_scalef_sh`, and scalar rounded `_mm_*_scalef_round_sh`.
- Packed and scalar half `reduce`: 128/256/512 packed `_mm*_reduce_ph`, 512-bit rounded `_mm512_*_reduce_round_ph`, scalar `_mm_reduce_sh`, and scalar rounded `_mm_*_reduce_round_sh`.
- Horizontal reductions over packed half vectors: `_mm*_reduce_add_ph`, `_mm*_reduce_mul_ph`, `_mm*_reduce_min_ph`, and `_mm*_reduce_max_ph`.
- Floating-point class masks: `_mm*_fpclass_ph_mask`, `_mm*_mask_fpclass_ph_mask`, `_mm_fpclass_sh_mask`, and `_mm_mask_fpclass_sh_mask`.
- Mask blends and half-vector permutations: `_mm*_mask_blend_ph`, `_mm*_permutex2var_ph`, and `_mm*_permutexvar_ph`.
- Conversions from integers and wider floats to half: signed/unsigned 16-, 32-, and 64-bit integer vectors to half; scalar `i32`/`u32` to scalar half; `ps`/`pd` to packed half; scalar `ss`/`sd` to scalar half.
- Conversions from half to integers: rounded and truncating conversions to signed/unsigned 16-, 32-, and 64-bit integer vectors and scalars. The visible range stops after `_mm512_cvttph_epu64`.

## APIs And Attributes

All exported functions in this chunk are Rust wrappers for Intel-style intrinsic names and are stabilized under `#[stable(feature = "stdarch_x86_avx512fp16", since = "1.94.0")]`. Most functions are `#[inline]` and `#[target_feature]`-gated.

Feature gates are width-sensitive:

- 128-bit and 256-bit packed forms generally use `#[target_feature(enable = "avx512fp16,avx512vl")]`.
- 512-bit packed forms and scalar `sh` forms generally use `#[target_feature(enable = "avx512fp16")]`.
- Horizontal reduction helpers also follow this split: 128/256 reduction helpers require `avx512fp16,avx512vl`, while 512-bit helpers require `avx512fp16`.

Immediate and rounding APIs use const generics plus legacy const-generic compatibility attributes:

- `IMM8` is validated with `static_assert_uimm_bits!(IMM8, 8)` for roundscale, reduce, and fpclass selectors.
- `ROUNDING` is validated with `static_assert_rounding!(ROUNDING)` for non-truncating conversion and arithmetic forms that expose embedded rounding.
- `SAE` is validated with `static_assert_sae!(SAE)` for suppress-all-exceptions control on truncating conversions or explicit SAE forms.
- `#[rustc_legacy_const_generics(...)]` preserves the historical x86 intrinsic argument order for const parameters.

Test-only `#[cfg_attr(test, assert_instr(...))]` annotations document expected instruction lowering, including `vrndscalesh`, `vscalefph`, `vscalefsh`, `vreduceph`, `vreducesh`, `vfpclassph`, `vfpclasssh`, `vcvtw2ph`, `vcvtuw2ph`, `vcvtdq2ph`, `vcvtudq2ph`, `vcvtqq2ph`, `vcvtuqq2ph`, `vcvtneps2ph`, `vcvtne2ps2ph`, `vcvtss2sh`, `vcvtpd2ph`, `vcvtsd2sh`, `vcvtph2*`, and `vcvttph2*`.

## Implementation Patterns

The wrappers are intentionally shallow. Public unmasked functions usually delegate to their masked form with a full mask and an undefined destination, while mask-zero functions delegate to the masked form with a zero destination.

Common examples visible in the chunk:

- `_mm_scalef_ph(a, b)` calls `_mm_mask_scalef_ph(_mm_undefined_ph(), 0xff, a, b)`.
- `_mm256_scalef_ph(a, b)` calls `_mm256_mask_scalef_ph(_mm256_undefined_ph(), 0xffff, a, b)`.
- `_mm512_scalef_ph(a, b)` calls `_mm512_mask_scalef_ph(_mm512_undefined_ph(), 0xffffffff, a, b)`.
- Mask-zero forms use `_mm_setzero_ph`, `_mm256_setzero_ph`, `_mm512_setzero_ph`, `f16x8::ZERO.as_m128h()`, `f16x16::ZERO.as_m256h()`, or integer zero constructors as appropriate.

The canonical operation usually lives in the masked function:

- Packed `scalef` lowers to `vscalefph_128`, `vscalefph_256`, or `vscalefph_512`; scalar `scalef_sh` lowers to `vscalefsh`.
- Packed `reduce` lowers to `vreduceph_128`, `vreduceph_256`, or `vreduceph_512`; scalar `reduce_sh` lowers to `vreducesh`.
- `roundscale_sh` lowers to `vrndscalesh`.
- `fpclass` lowers to `vfpclassph_*` or `vfpclasssh`.

For 512-bit forms with explicit rounding, the non-rounding wrapper commonly delegates to the rounded helper using `_MM_FROUND_CUR_DIRECTION`. For example `_mm512_mask_scalef_ph` delegates to `_mm512_mask_scalef_round_ph::<_MM_FROUND_CUR_DIRECTION>`.

Horizontal reductions are implemented directly with SIMD shuffles and smaller-width operations rather than a single backend intrinsic:

- Add/multiply reductions split lanes with `simd_shuffle!`, combine halves with `_mm_add_ph` or `_mm_mul_ph`, then extract final scalar `f16` values using `simd_extract!`.
- Min/max reductions similarly combine halves with `_mm_min_ph`/`_mm_max_ph`, then use scalar `_mm_min_sh`/`_mm_max_sh` for the final pair.
- 256-bit reductions split to 128-bit halves and delegate to 128-bit reductions; 512-bit reductions split to 256-bit halves and delegate to 256-bit reductions.

Blend and permutation wrappers are bitwise structural adapters:

- `_mm*_mask_blend_ph` uses `simd_select_bitmask(k, b, a)`.
- `_mm*_permutex2var_ph` casts half vectors to integer vectors, calls the corresponding `epi16` permutex intrinsic, then casts back to half.
- `_mm*_permutexvar_ph` follows the same cast-to-`epi16` and cast-back pattern.

Conversion wrappers use a mix of direct backend intrinsics, `simd_select_bitmask`, vector lane view methods, and `transmute`:

- Integer-to-half conversion from 16-bit integer vectors calls `vcvtw2ph_*` or `vcvtuw2ph_*` and masks with `simd_select_bitmask`.
- 32-bit and 64-bit integer-to-half conversion uses `vcvtdq2ph_*`, `vcvtudq2ph_*`, `vcvtqq2ph_*`, or `vcvtuqq2ph_*`, with some 128/256 forms accepting a `src` operand directly and other forms applying `simd_select_bitmask`.
- Scalar integer-to-half conversion uses `vcvtsi2sh` or `vcvtusi2sh`.
- Float-to-half conversion uses `vcvtneps2ph_*`, `vcvtne2ps2ph`, `vcvtss2sh`, `vcvtpd2ph_*`, and `vcvtsd2sh`.
- Half-to-integer conversion returns integer vector wrapper types by `transmute` from backend vector results such as `vcvtph2w_*`, `vcvtph2uw_*`, `vcvtph2dq_*`, `vcvtph2udq_*`, `vcvtph2qq_*`, `vcvtph2uqq_*`, and their truncating `vcvtt*` variants.

## Control Flow

There is no runtime branching beyond call delegation. Control flow is a repeated wrapper cascade:

1. The public wrapper is selected by target-feature gating at compile time.
2. Const generic immediates are validated at compile time.
3. Unmasked and mask-zero wrappers normalize arguments to the masked core form.
4. The core form calls a target intrinsic, SIMD helper, cast helper, or `transmute`.
5. The result is returned directly.

Masks implement the only conditional data behavior, but they are vector mask operands or bitmask selector inputs rather than Rust branches. A cleared mask bit either preserves `src` for writemask forms or writes zero for mask-zero forms. Full masks use `0xff`, `0xffff`, or `0xffffffff`, depending on the number of half lanes being operated on.

The chunk also contains a few scalar half operations whose documentation says only the lower half element is computed while upper packed elements are copied from `a` or selected from `src` according to mask bit 0. These scalar operations still use `__m128h` containers and `__mmask8`.

## State And Data

This chunk introduces no mutable global state, no structs, and no persistent data structures. Data is carried entirely through function parameters and local temporaries.

Relevant data representations include:

- Half vectors: `__m128h`, `__m256h`, and `__m512h`.
- Integer vectors: `__m128i`, `__m256i`, and `__m512i`.
- Wider floating vectors: `__m128`, `__m256`, `__m512`, `__m128d`, `__m256d`, and `__m512d`.
- Mask types: `__mmask8`, `__mmask16`, and `__mmask32`.
- Scalar half and integer values: `f16`, `i32`, and `u32`.

Most "state" is encoded in compile-time constants and CPU state:

- `IMM8`, `ROUNDING`, and `SAE` const parameters select instruction immediates.
- `_MM_FROUND_CUR_DIRECTION` delegates rounding mode to the processor's current MXCSR rounding control.
- `_MM_FROUND_NO_EXC`, where accepted, suppresses floating-point exceptions through the instruction immediate.
- Undefined destination helpers are safe only when the full mask ensures all lanes are written; partial-mask wrappers must pass caller-provided `src` or an explicit zero vector.

## Dependencies

Visible dependencies inside and outside this chunk include:

- Vector and mask aliases from the surrounding x86 `core_arch` module: `__m128h`, `__m256h`, `__m512h`, `__m128i`, `__m256i`, `__m512i`, `__m128`, `__m256`, `__m512`, `__m128d`, `__m256d`, `__m512d`, `__mmask8`, `__mmask16`, `__mmask32`, and `f16`.
- Zero and undefined constructors such as `_mm_undefined_ph`, `_mm256_undefined_ph`, `_mm512_undefined_ph`, `_mm_setzero_ph`, `_mm256_setzero_ph`, `_mm512_setzero_ph`, `_mm_undefined_si128`, `_mm256_undefined_si256`, `_mm512_undefined_epi32`, `_mm_setzero_si128`, `_mm256_setzero_si256`, and `_mm512_setzero_si512`.
- Vector constants and casts such as `f16x8::ZERO.as_m128h()`, `f16x16::ZERO.as_m256h()`, `_mm_castph_si128`, `_mm_castsi128_ph`, `_mm256_castph_si256`, `_mm256_castsi256_ph`, `_mm512_castph_si512`, and `_mm512_castsi512_ph`.
- SIMD/compiler helpers: `simd_shuffle!`, `simd_extract!`, `simd_select_bitmask`, and `transmute`.
- Immediate validation macros: `static_assert_uimm_bits!`, `static_assert_rounding!`, and `static_assert_sae!`.
- Existing half arithmetic/min/max wrappers used by horizontal reductions: `_mm_add_ph`, `_mm256_add_ph`, `_mm_mul_ph`, `_mm256_mul_ph`, `_mm_min_ph`, `_mm256_min_ph`, `_mm512_min_ph` indirectly through reductions, `_mm_max_ph`, `_mm256_max_ph`, `_mm_min_sh`, and `_mm_max_sh`.
- Integer permute wrappers from AVX-512BW/VL-style APIs: `_mm_permutex2var_epi16`, `_mm256_permutex2var_epi16`, `_mm512_permutex2var_epi16`, `_mm_permutexvar_epi16`, `_mm256_permutexvar_epi16`, and `_mm512_permutexvar_epi16`.
- Backend intrinsic wrappers such as `vrndscalesh`, `vscalefph_*`, `vscalefsh`, `vreduceph_*`, `vreducesh`, `vfpclassph_*`, `vfpclasssh`, `vcvtw2ph_*`, `vcvtuw2ph_*`, `vcvtdq2ph_*`, `vcvtudq2ph_*`, `vcvtqq2ph_*`, `vcvtuqq2ph_*`, `vcvtneps2ph_*`, `vcvtne2ps2ph`, `vcvtss2sh`, `vcvtpd2ph_*`, `vcvtsd2sh`, `vcvtph2*`, and `vcvttph2*`.

Cross-wrapper dependencies visible in this chunk are extensive. The strongest pattern is that each intrinsic family has an unmasked wrapper depending on a masked wrapper, a mask-zero wrapper depending on the same masked wrapper, and often a 512-bit rounded wrapper serving as the core implementation for non-rounded 512-bit variants.

## Risks And Edge Cases

- The chunk starts mid-documentation for `_mm_mask_roundscale_round_sh`. The unmasked `_mm_roundscale_round_sh` implementation and part of the surrounding doc context are in the previous chunk.
- The chunk ends at `_mm512_cvttph_epu64`, whose body calls `_mm512_mask_cvttph_epu64`; that masked helper is not visible until after line 15784.
- Undefined destination helpers such as `_mm_undefined_ph`, `_mm256_undefined_ph`, and `_mm512_undefined_epi32` are correct only when paired with full masks. A wrong mask constant would expose undefined lane contents.
- Mask widths vary by result lane count, not always by input register width. Examples include half-to-64-bit conversions using `__mmask8` even for `__m512i` results because there are eight 64-bit result lanes.
- Some conversion families reduce vector width: 512-bit integer inputs can produce `__m128h` or `__m256h` half outputs depending on source element width. Mixing result widths is easy to get wrong in a mechanical edit.
- Rounding and SAE validation macros are not interchangeable. Several truncating forms accept `SAE`, while non-truncating forms accept `ROUNDING`; using the wrong validator would change the legal const values.
- `_mm_cvt_roundu32_sh` names its const generic `SAE` but validates it with `static_assert_rounding!(SAE)` and passes it to `vcvtusi2sh`. This appears to treat the parameter as a rounding immediate despite the name; later reviewers should verify this naming against adjacent chunks or Intel naming.
- Horizontal reductions depend on exact shuffle masks and lane order. They are type-correct even if a shuffle mask is wrong, so test coverage is important.
- `transmute` is used for many integer conversion returns. It assumes ABI/layout equivalence between backend vector types and public integer vector wrapper types.
- Some wrappers implement masking by computing the full unmasked result first and then using `simd_select_bitmask`. That matches intrinsic semantics only if inactive lanes are allowed to be computed for these operations; exception behavior should be checked against the specific instruction when changing those paths.

## Unresolved Cross-Chunk References

- The immediately preceding chunk contains the beginning of the `roundscale_round_sh` group and the full unmasked `_mm_roundscale_round_sh` API that this chunk's first visible masked forms belong to.
- Definitions of backend intrinsic functions/macros such as `vscalefph_*`, `vreduceph_*`, `vcvt*`, `vcvtt*`, `static_assert_*`, SIMD macros, and vector aliases are outside this chunk.
- Test functions for the visible APIs are outside the requested line range; the inventory output shows matching tests later in this same source file, but they are not part of this chunk.
- The continuation after line 15784 defines `_mm512_mask_cvttph_epu64`, `_mm512_maskz_cvttph_epu64`, and likely explicit SAE forms for `_mm512_cvtt_roundph_epu64`. The visible `_mm512_cvttph_epu64` depends on that next-chunk masked helper.
- Intel documentation links in comments identify intended intrinsic semantics, but the local source does not include the external Intel reference text.
