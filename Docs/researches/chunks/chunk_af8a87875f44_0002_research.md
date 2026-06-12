# Chunk Research: chunk_af8a87875f44_0002

Source: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512bw.rs`

Line range: 4987-10302

## Scope

This chunk covers a large middle section of the AVX-512BW x86 intrinsic definitions. It starts at the signed 8-bit compare-mask family and ends at the masked 128-bit `shufflehi_epi16` wrapper. The next visible API after the chunk boundary is `_mm512_shuffle_epi8`, so byte shuffle APIs are not covered here except as an unresolved continuation.

Most functions are public Rust wrappers for Intel intrinsics with `#[target_feature]`, `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]`, and, for many pure-SIMD implementations, `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`. Full-width 512-bit entry points generally require `avx512bw`; 256-bit and 128-bit AVX-512 mask/VL variants generally require `avx512bw,avx512vl`.

## APIs In This Chunk

### Signed 8-bit compare masks

Lines 4989-5156 define:

- `_mm512_cmp_epi8_mask`, `_mm512_mask_cmp_epi8_mask`
- `_mm256_cmp_epi8_mask`, `_mm256_mask_cmp_epi8_mask`
- `_mm_cmp_epi8_mask`, `_mm_mask_cmp_epi8_mask`

These compare packed signed bytes and return lane masks (`__mmask64`, `__mmask32`, or `__mmask16`). The immediate operand is a const generic `IMM8: i32` validated with `static_assert_uimm_bits!(IMM8, 3)` and legacy-const-generic metadata.

The comparison mapping is implemented directly:

- `0`: equal
- `1`: less-than
- `2`: less-or-equal
- `3`: false
- `4`: not-equal
- `5`: greater-or-equal
- `6`: greater-than
- `7`: true

Masked forms materialize `k1` into an all-ones/zero vector with `simd_select_bitmask`; active lanes are then ANDed with the comparison result. For `IMM8 == 7`, masked forms return the input mask; for `IMM8 == 3`, they return zero.

### Scalar reductions over 16-bit and 8-bit lanes

Lines 5170-5887 define reductions for 256-bit and 128-bit vectors:

- Add: `_mm256_reduce_add_epi16`, `_mm256_mask_reduce_add_epi16`, `_mm_reduce_add_epi16`, `_mm_mask_reduce_add_epi16`, and equivalent `epi8` variants.
- Bitwise AND: `_mm256_reduce_and_epi16`, `_mm256_mask_reduce_and_epi16`, `_mm_reduce_and_epi16`, `_mm_mask_reduce_and_epi16`, and equivalent `epi8` variants.
- Signed max/min: `reduce_max_epi16`, `reduce_max_epi8`, `reduce_min_epi16`, `reduce_min_epi8`, with masked variants.
- Unsigned max/min: `reduce_max_epu16`, `reduce_max_epu8`, `reduce_min_epu16`, `reduce_min_epu8`, with masked variants.
- Multiply: `reduce_mul_epi16`, `reduce_mul_epi8`, with masked variants.
- Bitwise OR: `reduce_or_epi16`, `reduce_or_epi8`, with masked variants.

The unmasked forms convert `__m256i`/`__m128i` into the corresponding SIMD vector type and call `simd_reduce_*`. Masked forms select inactive lanes to the operation identity before reduction:

- Add and OR use zero.
- Multiply uses one.
- AND uses all ones via `_mm256_set1_epi64x(-1)` or `_mm_set1_epi64x(-1)` reinterpreted at lane width.
- Signed max uses type minimum (`-32768` for `i16`, `-128` for `i8`).
- Signed min uses type maximum (`0x7fff` for `i16`, `0x7f` for `i8`).
- Unsigned max uses zero.
- Unsigned min uses all-bits-one (`0xffff`, `0xff`).

The return type is the scalar lane type (`i16`, `i8`, `u16`, or `u8`), so these functions collapse vector state into one Rust integer.

### Unaligned loads/stores and masked memory operations

Lines 5899-6312 define unaligned loads and stores for packed 16-bit and 8-bit elements:

- Plain unaligned loads: `_mm512_loadu_epi16`, `_mm256_loadu_epi16`, `_mm_loadu_epi16`, `_mm512_loadu_epi8`, `_mm256_loadu_epi8`, `_mm_loadu_epi8`.
- Plain unaligned stores: `_mm512_storeu_epi16`, `_mm256_storeu_epi16`, `_mm_storeu_epi16`, `_mm512_storeu_epi8`, `_mm256_storeu_epi8`, `_mm_storeu_epi8`.
- Masked and zero-masked unaligned loads for all 512/256/128 widths and both element widths.
- Masked unaligned stores for all 512/256/128 widths and both element widths.

Plain forms use `ptr::read_unaligned` and `ptr::write_unaligned` after casting element pointers to vector pointer types. Masked forms convert the architectural mask to an all-ones/zero vector and use `simd_masked_load!` or `simd_masked_store!` with `SimdAlign::Unaligned`.

Zero-masked loads delegate to the writemask load with `_mm512_setzero_si512`, `_mm256_setzero_si256`, or `_mm_setzero_si128` as `src`.

### Multiply-add families

Lines 6324-6512 define:

- `_mm512_madd_epi16` and masked/zero-masked 512/256/128 variants.
- `_mm512_maddubs_epi16` and masked/zero-masked 512/256/128 variants.

The full-width `_mm512_madd_epi16` explicitly calls `vpmaddwd` via the x86 intrinsic and `transmute`. The comment says this avoids optimizer rewriting that would prevent `vpmaddwd` from being emitted in patterns such as Adler-32 widening addition.

The 512-bit unsigned-byte/signed-byte saturated multiply-add uses `vpmaddubsw`. Lower-width masked wrappers call existing lower-width base intrinsics such as `_mm256_madd_epi16`, `_mm_madd_epi16`, `_mm256_maddubs_epi16`, and `_mm_maddubs_epi16`, then apply `simd_select_bitmask`.

### Packing and saturation

Lines 6527-7059 define signed and unsigned pack operations:

- Signed saturation from 32-bit to 16-bit: `_mm512_packs_epi32`, plus masked/zero-masked 512/256/128 variants.
- Signed saturation from 16-bit to 8-bit: `_mm512_packs_epi16`, plus masked/zero-masked 512/256/128 variants.
- Unsigned saturation from 32-bit to 16-bit: `_mm512_packus_epi32`, plus masked/zero-masked 512/256/128 variants.
- Unsigned saturation from 16-bit to 8-bit: `_mm512_packus_epi16`, plus masked/zero-masked 512/256/128 variants.

The 512-bit base functions perform explicit clamping and lane reordering with `simd_imin`, `simd_imax`, casts, and constant `simd_shuffle!` index arrays. The shuffles preserve x86 pack ordering across 128-bit lanes rather than treating the entire vector as one linear sequence.

Masked forms compute the pack result and select it against `src`; zero-masked forms select it against zero vectors. Several lower-width masked forms delegate to existing lower-width `_mm256_*` or `_mm_*` pack intrinsics outside this exact implementation block.

### Unsigned averages

Lines 7074-7273 define average operations:

- `_mm512_avg_epu16` plus masked/zero-masked 512/256/128 wrappers.
- `_mm512_avg_epu8` plus masked/zero-masked 512/256/128 wrappers.

The base 512-bit implementations widen operands before adding, add one, then shift right by one, matching rounded unsigned average semantics. Results are cast back to the original lane width. Masked wrappers delegate to the base average and select against `src` or zero.

### 16-bit shifts

Lines 7287-8442 define 16-bit logical and arithmetic shifts:

- Scalar-count logical left: `_mm512_sll_epi16`, plus masked/zero-masked 512/256/128 variants.
- Immediate logical left: `_mm512_slli_epi16`, plus masked/zero-masked 512/256/128 variants.
- Per-lane variable logical left: `_mm512_sllv_epi16`, `_mm256_sllv_epi16`, `_mm_sllv_epi16`, plus masked/zero-masked variants.
- Scalar-count logical right: `_mm512_srl_epi16`, plus masked/zero-masked 512/256/128 variants.
- Immediate logical right: `_mm512_srli_epi16`, plus masked/zero-masked 512/256/128 variants.
- Per-lane variable logical right: `_mm512_srlv_epi16`, `_mm256_srlv_epi16`, `_mm_srlv_epi16`, plus masked/zero-masked variants.
- Scalar-count arithmetic right: `_mm512_sra_epi16`, plus masked/zero-masked 512/256/128 variants.
- Immediate arithmetic right: `_mm512_srai_epi16`, plus masked/zero-masked 512/256/128 variants.
- Per-lane variable arithmetic right: `_mm512_srav_epi16`, `_mm256_srav_epi16`, `_mm_srav_epi16`, plus masked/zero-masked variants.

Scalar-count variants call architecture intrinsics such as `vpsllw`, `vpsrlw`, and `vpsraw`. Immediate forms use const generics and validate 8-bit immediates. Logical immediate shifts return zero when the shift is at least the lane bit width. Arithmetic right immediate shifts clamp effective shifts to preserve sign semantics for large counts.

Per-lane variable shifts guard against oversized lane counts using `simd_lt(count, u16::BITS)` or equivalent logic. Oversized logical variable shifts yield zero; arithmetic variable shifts preserve signed semantics by using signed vectors and an overflow-safe selected count/result path.

One visible inconsistency is that `_mm512_srli_epi16` and `_mm512_mask_srli_epi16` use `const IMM8: u32`, while several lower-width `srli` masked forms use `const IMM8: i32`; a local comment says the document verifier appears incorrect. This is a cross-version/API consistency risk.

### Permutex operations

Lines 8456-8758 define 16-bit permute operations:

- Two-source permutex: `_mm512_permutex2var_epi16`, `_mm512_mask_permutex2var_epi16`, `_mm512_maskz_permutex2var_epi16`, `_mm512_mask2_permutex2var_epi16`, and corresponding 256/128 variants.
- Single-source permutex: `_mm512_permutexvar_epi16`, `_mm512_mask_permutexvar_epi16`, `_mm512_maskz_permutexvar_epi16`, and corresponding 256/128 variants.

The implementation uses architecture intrinsics such as `vpermi2w`, `vpermt2w`, `vpermw`, and width-specific variants, then applies mask selection. The `mask2` variants differ from normal mask wrappers: inactive lanes are copied from the `idx` operand rather than a separate `src` or zero.

Some `assert_instr` annotations are broad (`vperm`) where codegen may choose either `vpermi2w` or `vpermt2w`.

### Mask blend, broadcast, unpack, move, and set1

Lines 8773-9957 define:

- Mask blends for 16-bit and 8-bit lanes: `_mm512_mask_blend_epi16`, `_mm256_mask_blend_epi16`, `_mm_mask_blend_epi16`, and equivalent `epi8` variants.
- Broadcast low word/byte from an `__m128i`: `_mm512_broadcastw_epi16`, `_mm512_broadcastb_epi8`, plus masked/zero-masked 512/256/128 wrappers.
- Unpack high/low 16-bit and 8-bit lanes across 128-bit lanes: `_mm512_unpackhi_epi16`, `_mm512_unpackhi_epi8`, `_mm512_unpacklo_epi16`, `_mm512_unpacklo_epi8`, plus masked/zero-masked 512/256/128 wrappers.
- Masked moves for 16-bit and 8-bit lanes: `_mm512_mask_mov_epi16`, `_mm512_maskz_mov_epi16`, lower widths, and equivalent `epi8` variants.
- Masked scalar splat/set1 for 16-bit and 8-bit lanes: `_mm512_mask_set1_epi16`, `_mm512_maskz_set1_epi16`, lower widths, and equivalent `epi8` variants.

Blends are pure `simd_select_bitmask` operations selecting `b` when the corresponding mask bit is set and `a` otherwise. Broadcast base functions use `_mm512_castsi128_si512` and constant `simd_shuffle!` patterns to replicate lane 0. Unpack base functions use explicit `simd_shuffle!` index arrays that implement high/low interleaving within each 128-bit lane.

Masked move and set1 functions are thin select wrappers over existing vector values or scalar splats created by `_mm*_set1_epi16` and `_mm*_set1_epi8`.

### Shuffle high/low 16-bit lanes

Lines 9973-10302 define:

- `_mm512_shufflelo_epi16`, `_mm512_mask_shufflelo_epi16`, `_mm512_maskz_shufflelo_epi16`, plus 256/128 masked and zero-masked wrappers.
- `_mm512_shufflehi_epi16`, `_mm512_mask_shufflehi_epi16`, `_mm512_maskz_shufflehi_epi16`, plus 256/128 masked and zero-masked wrappers.

The 512-bit base implementations use `static_assert_uimm_bits!(IMM8, 8)` and `simd_shuffle!` index arrays derived from two-bit fields of `IMM8`. `shufflelo` permutes the low four 16-bit lanes in each 128-bit lane and copies the high four unchanged; `shufflehi` does the reverse. Lower-width wrappers delegate to `_mm256_shufflelo_epi16`, `_mm_shufflelo_epi16`, `_mm256_shufflehi_epi16`, or `_mm_shufflehi_epi16` and then apply writemask/zeromask selection.

The chunk ends immediately after `_mm_maskz_shufflehi_epi16`; the following byte shuffle family begins in the next chunk.

## Control Flow Patterns

Most functions are straight-line wrappers with a small number of recurring patterns:

- Convert `__m*` values to typed SIMD vectors with `.as_i8x*`, `.as_i16x*`, `.as_u8x*`, `.as_u16x*`, `.as_i32x*`, or `.as_m*`.
- Compute a base vector result using generic SIMD intrinsics, explicit x86 intrinsics, or an existing lower-width intrinsic.
- For writemask forms, use `simd_select_bitmask(k, computed, src)` to preserve inactive lanes.
- For zeromask forms, use `simd_select_bitmask(k, computed, ZERO)` or delegate to the writemask form with a zero source.
- For scalar masks returned from compares, use `simd_bitmask`.
- For immediates, validate with `static_assert_uimm_bits!` and branch on compile-time constants for x86-defined edge cases.

The only notable branching is within immediate compare/shift functions and the per-lane variable shift overflow guards.

## State And Side Effects

Most functions are pure value transformations with no persistent state. The only side-effecting APIs in this chunk are memory operations:

- Plain unaligned loads read from raw pointers.
- Plain unaligned stores write to raw pointers.
- Masked loads read only active lanes through `simd_masked_load!` semantics and fill inactive lanes from `src` or zero.
- Masked stores write active lanes through `simd_masked_store!`.

All memory functions are `unsafe`; callers are responsible for pointer validity, sufficient object size for active lanes, and Rust aliasing/provenance requirements. Alignment is explicitly not required.

## Dependencies

This chunk depends on module-level imports from the start of the file:

- `crate::core_arch::simd::*`
- `crate::core_arch::x86::*`
- `crate::intrinsics::simd::*`
- `crate::ptr`

Important local dependencies visible in the chunk include:

- SIMD helpers: `simd_select_bitmask`, `simd_select`, `simd_eq`, `simd_lt`, `simd_le`, `simd_ne`, `simd_ge`, `simd_gt`, `simd_and`, `simd_shl`, `simd_shr`, `simd_add`, `simd_cast`, `simd_bitmask`, `simd_shuffle!`, `simd_reduce_*`, `simd_imin`, `simd_imax`.
- Masked memory macros and alignment enum: `simd_masked_load!`, `simd_masked_store!`, `SimdAlign::Unaligned`.
- Vector aliases/constants: `i8x16`, `i8x32`, `i8x64`, `u8x16`, `u8x32`, `u8x64`, `i16x8`, `i16x16`, `i16x32`, `u16x8`, `u16x16`, `u16x32`, `i32x4`, `i32x8`, `i32x16`, and their `ZERO`/`splat` constructors.
- Architecture intrinsics: `vpmaddwd`, `vpmaddubsw`, `vpsllw`, `vpsrlw`, `vpsraw`, `vpermw`, `vpermw256`, `vpermw128`, and two-source permute intrinsics.
- Existing intrinsics outside this chunk: `_mm256_madd_epi16`, `_mm_madd_epi16`, `_mm256_maddubs_epi16`, `_mm_maddubs_epi16`, `_mm256_packs_epi32`, `_mm_packs_epi32`, `_mm256_packs_epi16`, `_mm_packs_epi16`, `_mm256_packus_epi32`, `_mm_packus_epi32`, `_mm256_packus_epi16`, `_mm_packus_epi16`, `_mm256_avg_epu16`, `_mm_avg_epu16`, `_mm256_avg_epu8`, `_mm_avg_epu8`, `_mm256_sll_epi16`, `_mm_sll_epi16`, `_mm256_srl_epi16`, `_mm_srl_epi16`, `_mm256_srli_epi16`, `_mm_srli_epi16`, `_mm256_sra_epi16`, `_mm_sra_epi16`, `_mm256_shufflelo_epi16`, `_mm_shufflelo_epi16`, `_mm256_shufflehi_epi16`, `_mm_shufflehi_epi16`, and set/cast helpers.

## Risks And Review Notes

- Raw pointer memory APIs are inherently unsafe. The code correctly uses unaligned reads/writes or masked memory macros, but the public contract still depends on caller-provided pointer validity and active-lane memory availability.
- Several `assert_instr` comments note expected instruction mismatches, for example `vmovups` used where comments say `vmovdqu16`/`vmovdqu8` should appear, and `vmovdqu*` where blend instructions are expected. These are likely test/codegen limitations but are relevant for instruction-level conformance.
- The mixed `u32` and `i32` const generic types in `srli_epi16` masked variants are visible and locally commented. This can surprise users and complicate generated documentation or test consistency.
- Many wrappers rely on lower-width intrinsics defined outside this chunk. Any behavioral mismatch in those external base functions propagates into the masked AVX-512VL wrappers here.
- Packing and unpacking are lane-order sensitive. The hand-written `simd_shuffle!` arrays are correctness-critical and must match x86 128-bit lane semantics.
- Reduction masked identities determine the result for an all-zero mask. This chunk implements mathematical identity behavior, but any documentation or test harness must verify this matches Intel intrinsic semantics for each operation.
- Functions implemented with generic SIMD plus `transmute` depend on vector layout compatibility among `__m*` and lane vector aliases. This is normal for `stdarch`, but changes to internal vector representations would be high risk.

## Unresolved Cross-Chunk References

- The chunk begins immediately after the signed 16-bit compare-mask family; the final lines before 4987 show the tail of a masked `epi16` compare. The full `epi16` compare API family must be researched in the previous chunk.
- Several lower-width base intrinsics called here are defined in other files or earlier chunks, including classic SSE/AVX2 arithmetic, pack, average, shift, broadcast, shuffle, and setzero/set1 helpers.
- The byte shuffle family starts just after line 10302 with `_mm512_shuffle_epi8`; its masked wrappers and related behavior are in the next chunk.
- The module-level test expectations use `assert_instr`; complete validation requires checking the repository's stdarch test setup and generated code checks outside this chunk.
