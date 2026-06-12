# Chunk Research: chunk_e9c6f75f9dcf_0004

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 14626-19935

## Scope and Boundaries

This chunk covers a dense block of AVX-512F Rust intrinsic wrappers. It begins inside the body of `_mm_cvtusepi64_epi32` from the previous chunk, at the final `vpmovusqd128` transmute and closing brace. The first complete API in this chunk is `_mm_mask_cvtusepi64_epi32` at line 14636. The chunk ends after the attributes for `_mm256_ror_epi64`; that function's signature and body begin at line 19937 in the next chunk.

The visible complete exports are 306 public functions. Nearly all are `#[inline]`, `#[target_feature(enable = "avx512f")]` or `#[target_feature(enable = "avx512f,avx512vl")]`, and `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]`. Test-only `assert_instr(...)` attributes bind wrappers to expected x86 instructions such as `vpmovusqd`, `vcvtps2dq`, `vgatherdpd`, `vscatterdps`, `vpcompressd`, `vexpandps`, and `vprolq`.

## API Groups

### Unsigned Saturating Narrow Conversions

Lines 14626-14845 expose AVX-512 unsigned saturating conversions from packed `u64` lanes into narrower integer lanes:

- `_mm_mask_cvtusepi64_epi32` and `_mm_maskz_cvtusepi64_epi32`, plus the preceding tail of `_mm_cvtusepi64_epi32`, target `vpmovusqd128`.
- `_mm512/_mm256/_mm` variants of `cvtusepi64_epi16`, `mask_cvtusepi64_epi16`, and `maskz_cvtusepi64_epi16` target `vpmovusqw`, `vpmovusqw256`, and `vpmovusqw128`.
- `_mm512/_mm256/_mm` variants of `cvtusepi64_epi8`, `mask_cvtusepi64_epi8`, and `maskz_cvtusepi64_epi8` target `vpmovusqb`, `vpmovusqb256`, and `vpmovusqb128`.

Control flow is direct: convert `__m*` wrappers to lane vectors with helpers like `as_u64x8`, pass a source vector or zero vector, apply mask bits, then `transmute` the intrinsic result back to `__m128i`.

### Floating-Point, Integer, and Half-Precision Conversions

Lines 14846-16633 provide conversion wrappers with explicit rounding, SAE, truncation, and mask behavior:

- `cvt_roundps_epi32/epu32`, `cvt_roundpd_epi32/epu32`, `cvt_roundpd_ps`, `cvt_roundps_pd`, `cvt_roundepi32_ps`, and `cvt_roundepu32_ps`.
- Half conversion families: `cvt_roundps_ph`, `cvtps_ph`, `cvt_roundph_ps`, and `cvtph_ps`, including 512-bit full-width and 256/128-bit AVX-512VL masked forms.
- Truncating conversion families: `cvtt_roundps_epi32/epu32`, `cvtt_roundpd_epi32/epu32`, `cvttps_epi32/epu32`, and `cvttpd_epi32/epu32`.

Const generic immediates use `#[rustc_legacy_const_generics(...)]` to preserve Intel intrinsic argument order. `ROUNDING` values are validated by `static_assert_rounding!`, `SAE` by `static_assert_sae!`, extended half-conversion rounding by `static_assert_extended_rounding!`, and 128/256-bit `IMM8` half conversions by `static_assert_uimm_bits!(IMM8, 8)`.

The wrappers mostly call LLVM/stdarch backend intrinsics directly (`vcvtps2dq`, `vcvtps2udq`, `vcvtpd2dq`, `vcvtpd2udq`, `vcvtpd2ps`, `vcvtdq2ps`, `vcvtudq2ps`, `vcvtps2ph`, `vcvtph2ps`, `vcvttps2dq`, `vcvttps2udq`, `vcvttpd2dq`, `vcvttpd2udq`, and 128/256-bit suffixed forms). Some integer-to-float masked forms compute an unmasked conversion and then apply `simd_select_bitmask` against either `src` or a zero vector.

### Constructors and Setters

Lines 16645-16977 implement const vector constructors:

- `_mm512_setzero_pd`, `_mm512_setzero_ps`, `_mm512_setzero`, `_mm512_setzero_si512`, and `_mm512_setzero_epi32` return all-zero vector values using `mem::zeroed()` in a const unsafe block.
- `_mm512_setr_epi32`, `_mm512_set_epi8`, `_mm512_set_epi16`, `_mm512_set_epi64`, and `_mm512_setr_epi64` build lane vectors with `i32x16::new`, `i8x64::from_array`, `i16x32::new`, or `i64x8::new`, then transmute.
- `_mm512_set4_epi32`, `_mm512_set4_ps`, `_mm512_set4_pd`, `_mm512_setr4_epi32`, `_mm512_setr4_ps`, and `_mm512_setr4_pd` repeat a four-element pattern through existing `_mm512_set_*` helpers.

These constructors are `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`, so const use depends on that unstable feature even though the public AVX-512 API itself is stable.

### Gather and Scatter Memory Operations

Lines 16987-18818 define unsafe indexed memory operations. The 512-bit gather families cover `i32` and `i64` indices into `f64`, `f32`, `i32`, and `i64` element arrays, with masked and unmasked variants. The 512-bit scatter families mirror these for stores. Lines 17812-18818 extend the pattern to 256-bit and 128-bit AVX-512VL scatter/gather wrappers.

Every gather/scatter function has a const generic `SCALE` and calls `static_assert_imm8_scale!(SCALE)`, restricting scale to the legal immediate values described in the docs: 1, 2, 4, or 8. Pointers are cast to byte pointers before invoking low-level `vgather*`, `vpgather*`, `vscatter*`, or `vpscatter*` helpers. Masks are passed as `i8`, `i16`, or `__mmask8`/`__mmask16` depending on lane count. Unmasked gathers pass all-active masks such as `-1`; unmasked scatters pass `0xff` or equivalent all-active masks.

These functions are the main stateful APIs in this chunk. Gathers read through raw `*const T` bases; scatters write through raw `*mut T` bases. The wrappers do not perform bounds, alignment, aliasing, provenance, or address-overflow checks. That is why they are declared `pub unsafe fn`.

### Compress, Compress-Store, and Expand

Lines 18827-19478 implement register compress/expand and unsafe compress-store APIs for 32-bit integer, 64-bit integer, single-precision, and double-precision lanes:

- Register `compress` wrappers use `vpcompressd`, `vpcompressq`, `vcompressps`, or `vcompresspd` in 512/256/128-bit forms. Masked forms copy inactive lanes from `src`; maskz forms use zero vectors.
- `compressstoreu` wrappers call `vcompressstored`, `vcompressstoreq`, `vcompressstoreps`, and `vcompressstorepd` in 512/256/128-bit forms. These write only active compressed lanes to unaligned memory and are unsafe raw-pointer stores.
- Register `expand` wrappers use `vpexpandd`, `vpexpandq`, `vexpandps`, and `vexpandpd` in 512/256/128-bit forms. Masked forms copy inactive lanes from `src`; maskz forms zero inactive lanes.

The dataflow is still single-call wrapper logic: reinterpret input vectors with `as_i32x16`, `as_i64x8`, `as_f32x16`, `as_f64x8`, or narrower lane helpers, call the backend intrinsic, then transmute the result to the public vector type.

### Immediate Rotate Wrappers

Lines 19489-19926 expose complete immediate rotate wrappers for 32-bit lanes and the first complete 64-bit rotate subset:

- Complete 32-bit groups: `_mm512/_mm256/_mm_rol_epi32`, their `mask` and `maskz` forms, and matching `_ror_epi32` forms.
- Complete 64-bit left-rotate groups: `_mm512/_mm256/_mm_rol_epi64`, their `mask` and `maskz` forms.
- Complete 512-bit 64-bit right-rotate group: `_mm512_ror_epi64`, `_mm512_mask_ror_epi64`, and `_mm512_maskz_ror_epi64`.

These are `pub const fn`, validate `IMM8` with `static_assert_uimm_bits!(IMM8, 8)`, then lower immediate rotation to the corresponding variable-rotate wrapper by broadcasting the immediate with `_mm512_set1_epi32`, `_mm256_set1_epi32`, `_mm_set1_epi32`, `_mm512_set1_epi64`, `_mm256_set1_epi64x`, or `_mm_set1_epi64x`. The test attributes expect `vprold` or `vprolq`; right rotates are implemented through the existing `rorv` helpers even though the assertion names sometimes reference `vprol*` with transformed immediates.

## Control Flow and State

There is no branching beyond compile-time const assertions and mask behavior inside hardware/backend intrinsics. Function bodies are intentionally thin, generally following one of these patterns:

- Validate a const immediate, convert public vector wrappers to lane vectors, call a backend intrinsic, then `transmute`.
- For writemask forms, pass `src` as the merge vector; for zero-mask forms, pass the matching zero vector.
- For some conversion wrappers without direct masked backend support, compute a full vector and use `simd_select_bitmask` to merge with `src` or zero.
- For memory operations, cast typed base pointers to byte pointers and delegate to gather/scatter/compress-store backend intrinsics.
- For immediate rotates, broadcast `IMM8` and delegate to already-defined variable rotate wrappers.

Mutable program state is only visible through unsafe memory stores in scatter and compress-store wrappers. Floating-point conversion state may depend on MXCSR rounding mode when `_MM_FROUND_CUR_DIRECTION` is used, and SAE/rounding immediates influence exception behavior at the instruction level.

## Dependencies

This chunk depends on public SIMD wrapper types and mask aliases defined elsewhere in the file/module: `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, `__m512`, `__m512d`, `__m512i`, `__mmask8`, and `__mmask16`.

It also depends on internal lane-vector types and constants such as `i8x64`, `i16x32`, `i32x4`, `i32x8`, `i32x16`, `i64x2`, `i64x4`, `i64x8`, `u8x16`, `u16x8`, `u32x4`, `u32x8`, `u32x16`, `u64x2`, `u64x4`, `u64x8`, `f32x4`, `f32x8`, `f32x16`, `f64x2`, `f64x4`, and `f64x8`.

Backend intrinsic/helper dependencies visible in this chunk include `vpmovusqd128`, `vpmovusqw*`, `vpmovusqb*`, the `vcvt*` conversion family, `vgather*`, `vpgather*`, `vscatter*`, `vpscatter*`, `vpcompress*`, `vcompress*`, `vcompressstore*`, `vpexpand*`, `vexpand*`, and rotate helpers such as `_mm512_rolv_epi32`, `_mm512_maskz_rorv_epi64`, and related 256/128-bit variants.

Macro dependencies include `static_assert_rounding!`, `static_assert_sae!`, `static_assert_extended_rounding!`, `static_assert_uimm_bits!`, `static_assert_imm8_scale!`, and test-only `assert_instr`. General Rust/core dependencies include `transmute`, `mem::zeroed`, const generics, `#[target_feature]`, `#[rustc_legacy_const_generics]`, and `#[rustc_const_unstable]`.

## Risks and Edge Cases

The largest correctness risk is signature-to-instruction correspondence. Many wrappers differ only by lane width, signedness, mask width, and source/zero merge policy. A wrong `as_*x*` conversion, zero vector type, mask width, or backend intrinsic suffix would silently expose the wrong Intel intrinsic semantics.

Gather/scatter/compress-store wrappers carry raw-pointer unsafety. Callers must provide valid bases for every active indexed lane, respect Rust aliasing/provenance rules, and avoid address overflow from `base + index * SCALE`. The wrappers do not guard against invalid masks, out-of-bounds indices, unaligned-but-invalid addresses, or overlapping stores.

Rounding and SAE wrappers rely on const assertions. If an accepted immediate does not match the legal Intel encoding for the target instruction, the generated instruction could round incorrectly or suppress/report exceptions incorrectly. Half-precision conversion has two validation paths (`static_assert_extended_rounding!` and generic 8-bit immediate validation), so consistency with Intel semantics should be checked across chunks.

The constructor functions rely on lane ordering conventions. `_mm512_set*` and `_mm512_setr*` intentionally reverse or preserve argument order differently; regressions here tend to pass type checks while breaking ABI-level expectations.

Immediate rotate wrappers are layered on variable-rotate wrappers and set1 constructors defined elsewhere. Any mismatch in broadcast lane type, signed cast for 64-bit immediates, or variable-rotate helper semantics would affect every immediate rotate wrapper in this chunk.

## Unresolved Cross-Chunk References

- `_mm_cvtusepi64_epi32` starts before line 14626; only its final body line is visible here.
- The plain full-mask `_mm512_cvtusepi64_epi32`, `_mm256_cvtusepi64_epi32`, and related preceding conversion context are outside this chunk.
- `_mm512_set_epi32`, `_mm512_set_ps`, `_mm512_set_pd`, `_mm256_cvtph_ps`, `_mm_cvtph_ps`, and all set1 helpers used by this chunk are defined outside the visible range.
- Most backend intrinsics and vector wrapper methods are defined outside this chunk, including all `vcvt*`, `vgather*`, `vscatter*`, `vpcompress*`, `vexpand*`, `as_*x*`, and `simd_select_bitmask` definitions.
- The 64-bit right-rotate AVX-512VL group is split: `_mm256_ror_epi64` begins immediately after this chunk, and its mask/maskz plus 128-bit forms are not visible here.
- The safety contracts for raw-pointer gather/scatter/store APIs are documented only through local comments and Rust `unsafe`; any broader module-level safety policy must be reconciled with adjacent chunks.
