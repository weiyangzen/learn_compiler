# Chunk Research: chunk_b49937d776ad_0002

Source path: `sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/avx512f.rs`

Line range: 5145-11356

## Scope

This chunk is a large middle section of the AVX-512F x86 intrinsic wrapper file in Rust `core_arch`. It exposes many public `#[target_feature(enable = "avx512f")]` `unsafe fn` wrappers for Intel-style `_mm512_*` intrinsics. Most functions are thin translations from Rust newtype vector arguments (`__m512`, `__m512d`, `__m512i`, `__m256`, `__m256d`, `__m256i`, `__m128`, `__m128d`, `__m128i`) into internal SIMD vector types, call LLVM/platform intrinsic declarations or `simd_shuffle*`/`simd_select_bitmask`, then `transmute` back into the public vector type.

The chunk starts in the middle of the single-precision-to-unsigned-integer conversion family and ends in the middle of the `f64x4` broadcast family. It is not a complete semantic unit by itself; neighboring chunks define preceding conversion wrappers and following broadcast/blend/logic wrappers.

## API Surface

### Float/integer conversion wrappers

Lines 5145-5872 cover conversion intrinsics:

- `_mm512_mask_cvtps_epu32`, `_mm512_maskz_cvtps_epu32`.
- `_mm512_cvtps_pd`, `_mm512_mask_cvtps_pd`, `_mm512_maskz_cvtps_pd`.
- Rounding-controlled `_mm512_cvt_roundps_epi32`, `_mm512_mask_cvt_roundps_epi32`, `_mm512_maskz_cvt_roundps_epi32`.
- Rounding-controlled unsigned variants `_mm512_cvt_roundps_epu32`, `_mm512_mask_cvt_roundps_epu32`, `_mm512_maskz_cvt_roundps_epu32`.
- SAE-controlled `_mm512_cvt_roundps_pd`, `_mm512_mask_cvt_roundps_pd`, `_mm512_maskz_cvt_roundps_pd`.
- Truncating conversion with SAE: `_mm512_cvtt_roundps_epi32`, `_mm512_mask_cvtt_roundps_epi32`, `_mm512_maskz_cvtt_roundps_epi32`, `_mm512_cvtt_roundps_epu32`, `_mm512_mask_cvtt_roundps_epu32`, `_mm512_maskz_cvtt_roundps_epu32`, `_mm512_cvtt_roundpd_epi32`, `_mm512_mask_cvtt_roundpd_epi32`, `_mm512_maskz_cvtt_roundpd_epi32`, `_mm512_cvtt_roundpd_epu32`, `_mm512_mask_cvtt_roundpd_epu32`, `_mm512_maskz_cvtt_roundpd_epu32`.
- Non-rounding truncating aliases using current direction defaults: `_mm512_cvttps_epi32`, `_mm512_mask_cvttps_epi32`, `_mm512_maskz_cvttps_epi32`, `_mm512_cvttps_epu32`, `_mm512_mask_cvttps_epu32`, `_mm512_maskz_cvttps_epu32`, `_mm512_cvttpd_epi32`, `_mm512_mask_cvttpd_epi32`, `_mm512_maskz_cvttpd_epi32`, `_mm512_cvttpd_epu32`, `_mm512_mask_cvttpd_epu32`, `_mm512_maskz_cvttpd_epu32`.

These wrappers rely on LLVM intrinsics such as `vcvtps2dq`, `vcvtps2udq`, `vcvtps2pd`, `vcvttps2dq`, `vcvttps2udq`, `vcvttpd2dq`, and `vcvttpd2udq` declared later in the same file. Writemask variants pass `src` as the merge vector. Zero-mask variants pass an all-zero vector from `_mm512_setzero_*` or `_mm256_setzero_*`.

### Zero and set helpers

Lines 5887-5918 provide:

- `_mm512_setzero_pd`, `_mm512_setzero_ps`, `_mm512_setzero_si512`.
- `_mm512_setr_epi32`, which constructs an `__m512i` from 16 `i32` values in row order.

The zero helpers use `mem::zeroed()` for vector newtypes. This is a shared dependency for many maskz functions later in the chunk.

### Gather and scatter wrappers

Lines 5949-6683 expose AVX-512 gather/scatter wrappers over raw byte pointers:

- Floating gather: `_mm512_i32gather_pd`, `_mm512_mask_i32gather_pd`, `_mm512_i64gather_pd`, `_mm512_mask_i64gather_pd`, `_mm512_i64gather_ps`, `_mm512_mask_i64gather_ps`, `_mm512_i32gather_ps`, `_mm512_mask_i32gather_ps`.
- Integer gather: `_mm512_i32gather_epi32`, `_mm512_mask_i32gather_epi32`, `_mm512_i32gather_epi64`, `_mm512_mask_i32gather_epi64`, `_mm512_i64gather_epi64`, `_mm512_mask_i64gather_epi64`, `_mm512_i64gather_epi32`, `_mm512_mask_i64gather_epi32`.
- Floating scatter: `_mm512_i32scatter_pd`, `_mm512_mask_i32scatter_pd`, `_mm512_i64scatter_pd`, `_mm512_mask_i64scatter_pd`, `_mm512_i32scatter_ps`, `_mm512_mask_i32scatter_ps`, `_mm512_i64scatter_ps`, `_mm512_mask_i64scatter_ps`.
- Integer scatter: `_mm512_i32scatter_epi64`, `_mm512_mask_i32scatter_epi64`, `_mm512_i64scatter_epi64`, `_mm512_mask_i64scatter_epi64`, `_mm512_i32scatter_epi32`, `_mm512_mask_i32scatter_epi32`, `_mm512_i64scatter_epi32`, `_mm512_mask_i64scatter_epi32`.

All gather/scatter functions take `slice: *const u8` or `slice: *mut u8` and cast it to `*const i8` or `*mut i8` before calling the corresponding external intrinsic. The `scale` argument is marked const via `#[rustc_args_required_const(...)]` and dispatched through `constify_imm8_gather!` in most wrappers. One masked `i32gather_epi32` path uses `constify_imm8!` instead of `constify_imm8_gather!`, which is worth preserving or reviewing against the intended scale restrictions.

### Rotates, shifts, and variable shifts

Lines 6693-7798 expose rotate and shift families:

- Immediate rotates: `_mm512_rol_epi32`, `_mm512_mask_rol_epi32`, `_mm512_maskz_rol_epi32`, `_mm512_ror_epi32`, `_mm512_mask_ror_epi32`, `_mm512_maskz_ror_epi32`, plus 64-bit variants.
- Immediate logical shifts: `_mm512_slli_epi32`, `_mm512_mask_slli_epi32`, `_mm512_maskz_slli_epi32`, `_mm512_srli_epi32`, `_mm512_mask_srli_epi32`, `_mm512_maskz_srli_epi32`, plus 64-bit variants.
- Scalar-count vector shifts: `_mm512_sll_epi32`, `_mm512_mask_sll_epi32`, `_mm512_maskz_sll_epi32`, `_mm512_srl_epi32`, `_mm512_mask_srl_epi32`, `_mm512_maskz_srl_epi32`, `_mm512_sll_epi64`, `_mm512_mask_sll_epi64`, `_mm512_maskz_sll_epi64`, `_mm512_srl_epi64`, `_mm512_mask_srl_epi64`, `_mm512_maskz_srl_epi64`, `_mm512_sra_epi32`, `_mm512_mask_sra_epi32`, `_mm512_maskz_sra_epi32`, `_mm512_sra_epi64`, `_mm512_mask_sra_epi64`, `_mm512_maskz_sra_epi64`.
- Immediate arithmetic shifts: `_mm512_srai_epi32`, `_mm512_mask_srai_epi32`, `_mm512_maskz_srai_epi32`, `_mm512_srai_epi64`, `_mm512_mask_srai_epi64`, `_mm512_maskz_srai_epi64`.
- Per-lane variable arithmetic shifts and rotates: `_mm512_srav_epi32`, `_mm512_mask_srav_epi32`, `_mm512_maskz_srav_epi32`, `_mm512_srav_epi64`, `_mm512_mask_srav_epi64`, `_mm512_maskz_srav_epi64`, `_mm512_rolv_epi32`, `_mm512_mask_rolv_epi32`, `_mm512_maskz_rolv_epi32`, `_mm512_rorv_epi32`, `_mm512_mask_rorv_epi32`, `_mm512_maskz_rorv_epi32`, `_mm512_rolv_epi64`, `_mm512_mask_rolv_epi64`, `_mm512_maskz_rolv_epi64`, `_mm512_rorv_epi64`, `_mm512_mask_rorv_epi64`, `_mm512_maskz_rorv_epi64`.
- Variable logical shifts: `_mm512_sllv_epi32`, `_mm512_mask_sllv_epi32`, `_mm512_maskz_sllv_epi32`, `_mm512_srlv_epi32`, `_mm512_mask_srlv_epi32`, `_mm512_maskz_srlv_epi32`, `_mm512_sllv_epi64`, `_mm512_mask_sllv_epi64`, `_mm512_maskz_sllv_epi64`, `_mm512_srlv_epi64`, `_mm512_mask_srlv_epi64`, `_mm512_maskz_srlv_epi64`.

Immediate variants use small local `macro_rules! call` blocks and `constify_imm8_sae!`. Scalar-count and variable-count variants call declared LLVM intrinsics directly and merge with `simd_select_bitmask` for masks.

### Permutes and permutex variants

Lines 7811-8499 implement permute families:

- Immediate lane permutes: `_mm512_permute_ps`, `_mm512_mask_permute_ps`, `_mm512_maskz_permute_ps`, `_mm512_permute_pd`, `_mm512_mask_permute_pd`, `_mm512_maskz_permute_pd`, `_mm512_permutex_epi64`, `_mm512_mask_permutex_epi64`, `_mm512_maskz_permutex_epi64`, `_mm512_permutex_pd`, `_mm512_mask_permutex_pd`, `_mm512_maskz_permutex_pd`.
- Variable index permutes: `_mm512_permutevar_epi32`, `_mm512_mask_permutevar_epi32`, `_mm512_permutevar_ps`, `_mm512_mask_permutevar_ps`, `_mm512_maskz_permutevar_ps`, `_mm512_permutevar_pd`, `_mm512_mask_permutevar_pd`, `_mm512_maskz_permutevar_pd`.
- Full-width permutex variants: `_mm512_permutexvar_epi32`, `_mm512_mask_permutexvar_epi32`, `_mm512_maskz_permutexvar_epi32`, `_mm512_permutexvar_epi64`, `_mm512_mask_permutexvar_epi64`, `_mm512_maskz_permutexvar_epi64`, `_mm512_permutexvar_ps`, `_mm512_mask_permutexvar_ps`, `_mm512_maskz_permutexvar_ps`, `_mm512_permutexvar_pd`, `_mm512_mask_permutexvar_pd`, `_mm512_maskz_permutexvar_pd`.
- Two-source permutex variants: `_mm512_permutex2var_epi32`, `_mm512_mask_permutex2var_epi32`, `_mm512_maskz_permutex2var_epi32`, `_mm512_mask2_permutex2var_epi32`, plus epi64, ps, and pd variants.

The immediate forms call `vpermilps`, `vpermilpd`, `vpermq`, and similar declarations through `constify_imm8_sae!`. Variable forms call `vpermd`, `vpermq`, `vpermps`, `vpermpd`, `vpermi2d`, `vpermi2q`, `vpermi2ps`, and `vpermi2pd`.

### Manual shuffle expansions

Lines 8517-10136 implement many shuffle APIs by expanding immediate values into explicit `simd_shuffle16` or `simd_shuffle8` masks:

- `_mm512_shuffle_epi32`, `_mm512_mask_shuffle_epi32`, `_mm512_maskz_shuffle_epi32`.
- `_mm512_shuffle_ps`, `_mm512_mask_shuffle_ps`, `_mm512_maskz_shuffle_ps`.
- `_mm512_shuffle_pd`, `_mm512_mask_shuffle_pd`, `_mm512_maskz_shuffle_pd`.
- Cross-128-bit lane shuffles: `_mm512_shuffle_i32x4`, `_mm512_mask_shuffle_i32x4`, `_mm512_maskz_shuffle_i32x4`, `_mm512_shuffle_i64x2`, `_mm512_mask_shuffle_i64x2`, `_mm512_maskz_shuffle_i64x2`, `_mm512_shuffle_f32x4`, `_mm512_mask_shuffle_f32x4`, `_mm512_maskz_shuffle_f32x4`, `_mm512_shuffle_f64x2`, `_mm512_mask_shuffle_f64x2`, `_mm512_maskz_shuffle_f64x2`.
- `_mm512_extractf32x4_ps`.

These functions are more complex than most of the chunk. They assert immediate bounds (`0..=255` or `0..=3` depending on the operation), mask the immediate to `u8`, then use nested local macros and `match` arms to materialize a compile-time shuffle mask. Masked variants compute the full shuffle, then choose between shuffled lanes and `src` or zero.

### Duplicate, insert, unpack, cast, and broadcast wrappers

Lines 10152-11356 cover:

- Duplicates: `_mm512_moveldup_ps`, `_mm512_mask_moveldup_ps`, `_mm512_maskz_moveldup_ps`, `_mm512_movehdup_ps`, `_mm512_mask_movehdup_ps`, `_mm512_maskz_movehdup_ps`, `_mm512_movedup_pd`, `_mm512_mask_movedup_pd`, `_mm512_maskz_movedup_pd`.
- Inserts: `_mm512_inserti32x4`, `_mm512_mask_inserti32x4`, `_mm512_maskz_inserti32x4`, `_mm512_inserti64x4`, `_mm512_mask_inserti64x4`, `_mm512_maskz_inserti64x4`, `_mm512_insertf32x4`, `_mm512_mask_insertf32x4`, `_mm512_maskz_insertf32x4`, `_mm512_insertf64x4`, `_mm512_mask_insertf64x4`, `_mm512_maskz_insertf64x4`.
- Unpacks: `_mm512_unpackhi_epi32`, `_mm512_mask_unpackhi_epi32`, `_mm512_maskz_unpackhi_epi32`, `_mm512_unpackhi_epi64`, `_mm512_mask_unpackhi_epi64`, `_mm512_maskz_unpackhi_epi64`, `_mm512_unpackhi_ps`, `_mm512_mask_unpackhi_ps`, `_mm512_maskz_unpackhi_ps`, `_mm512_unpackhi_pd`, `_mm512_mask_unpackhi_pd`, `_mm512_maskz_unpackhi_pd`, and corresponding `unpacklo` variants.
- Casts between 128/256/512-bit vector newtypes: `_mm512_castps128_ps512`, `_mm512_castps256_ps512`, `_mm512_castps512_ps128`, `_mm512_castps512_ps256`, `_mm512_castps_pd`, `_mm512_castps_si512`, `_mm512_castpd128_pd512`, `_mm512_castpd256_pd512`, `_mm512_castpd512_pd128`, `_mm512_castpd512_pd256`, `_mm512_castpd_ps`, `_mm512_castpd_si512`, `_mm512_castsi128_si512`, `_mm512_castsi256_si512`, `_mm512_castsi512_si128`, `_mm512_castsi512_si256`, `_mm512_castsi512_ps`, `_mm512_castsi512_pd`.
- Broadcasts: `_mm512_broadcastd_epi32`, `_mm512_mask_broadcastd_epi32`, `_mm512_maskz_broadcastd_epi32`, `_mm512_broadcastq_epi64`, `_mm512_mask_broadcastq_epi64`, `_mm512_maskz_broadcastq_epi64`, `_mm512_broadcastss_ps`, `_mm512_mask_broadcastss_ps`, `_mm512_maskz_broadcastss_ps`, `_mm512_broadcastsd_pd`, `_mm512_mask_broadcastsd_pd`, `_mm512_maskz_broadcastsd_pd`, `_mm512_broadcast_i32x4`, `_mm512_mask_broadcast_i32x4`, `_mm512_maskz_broadcast_i32x4`, `_mm512_broadcast_i64x4`, `_mm512_mask_broadcast_i64x4`, `_mm512_maskz_broadcast_i64x4`, `_mm512_broadcast_f32x4`, `_mm512_mask_broadcast_f32x4`, `_mm512_maskz_broadcast_f32x4`, `_mm512_broadcast_f64x4`.

The final API in range, `_mm512_broadcast_f64x4`, is only the unmasked base form. Its masked and zero-masked variants begin immediately after this chunk.

## Control Flow Patterns

Most functions are straight-line wrappers with one of these patterns:

- Convert input newtypes to lane vectors with `as_f32x16`, `as_f64x8`, `as_i32x16`, `as_i64x8`, `as_u32x16`, or narrower variants.
- Call a declared target intrinsic or a generic SIMD helper.
- For regular variants, `transmute` the result to the public vector newtype.
- For writemask variants, compute the operation result and return `simd_select_bitmask(k, result, src_lanes)`.
- For zeromask variants, compute the operation result and return `simd_select_bitmask(k, result, zero_lanes)`.

The non-trivial control flow is localized:

- Immediate-controlled wrappers use a local `macro_rules! call` plus `constify_imm*` macros. This forces the immediate into a compile-time constant accepted by the LLVM intrinsic.
- Hand-written shuffle functions use nested local macros plus `match` on immediate bit fields. The `match` structure encodes immediate decoding rather than runtime branching intended for final codegen.
- Insert/extract functions use `assert!` for immediate range validation, then `match imm8 & mask` to select a shuffle pattern.
- Gather/scatter wrappers use local macros for scale dispatch and make the actual memory operation in the macro expansion.

There are no loops, persistent data structures, or dynamic allocation in this chunk.

## State and Data Semantics

The chunk does not define mutable global state. State exists only as lane vectors in local variables:

- `src` values model the merge state for writemask variants.
- zero vectors from `_mm512_setzero_*` and `_mm256_setzero_*` model inactive lanes for maskz variants.
- `mask`/`k` values are `__mmask16` or `__mmask8` and are passed directly to `simd_select_bitmask` or cast to `i16`/`i8` for LLVM gather/scatter intrinsics.
- Gather wrappers use a zero vector and an all-ones mask (`-1`) for unmasked loads.
- Scatter wrappers use an all-ones mask (`-1`) for unmasked stores.
- Cast helpers that widen smaller vectors use `simd_shuffle*` with filler vectors from `_mm*_set1_*(-1)` or equivalent. Per the public API documentation in this chunk, the upper lanes are undefined; implementation fills them with a deterministic placeholder to satisfy Rust vector construction.

Because these functions are `unsafe` and `#[target_feature(enable = "avx512f")]`, callers must satisfy CPU feature requirements and pointer validity where raw memory access occurs.

## Dependencies

Visible dependencies in this chunk include:

- Public vector and mask types from `x86::mod.rs`: `__m512`, `__m512d`, `__m512i`, `__m256`, `__m256d`, `__m256i`, `__m128`, `__m128d`, `__m128i`, `__mmask16`, and `__mmask8`.
- Internal SIMD vector aliases such as `f32x16`, `f64x8`, `i32x16`, `i64x8`, `u32x16`, `i32x8`.
- Extension methods such as `as_f32x16`, `as_f64x8`, `as_i32x16`, `as_i64x8`, and related conversions.
- Generic SIMD helpers: `simd_shuffle2`, `simd_shuffle4`, `simd_shuffle8`, `simd_shuffle16`, `simd_select_bitmask`, and arithmetic/logical helpers where applicable.
- `transmute` and `mem::zeroed`.
- x86 constification macros from `core_arch/src/x86/macros.rs`: `constify_imm4_round!`, `constify_imm4_sae!`, `constify_imm8_gather!`, `constify_imm8!`, and `constify_imm8_sae!`.
- LLVM or platform intrinsic declarations later in this same source file, including conversion, gather/scatter, rotate, shift, permute, and compare/permute functions.
- Test-only `#[cfg_attr(test, assert_instr(...))]` annotations, which assert expected assembly mnemonics in stdarch tests. Several comments note expected Intel mnemonic mismatches where LLVM generates a related instruction.

## Risks and Edge Cases

- **Chunk boundary incompleteness:** The range begins after `_mm512_cvtps_epu32` and ends before `_mm512_mask_broadcast_f64x4`; full family-level reasoning requires adjacent chunks.
- **Raw pointer memory safety:** Gather/scatter APIs accept byte pointers and offsets with scale. The wrappers do not validate alignment, addressability, aliasing, or offset overflow. Safety is delegated to intrinsic semantics and caller obligations.
- **Scale immediate validation:** Gather/scatter scale dispatch depends on `constify_imm8_gather!` or, in one visible masked `i32gather_epi32` case, `constify_imm8!`. If these macros differ in accepted values, behavior or diagnostics can diverge across gather variants.
- **Immediate range assertions:** Some manual shuffle/insert/extract functions use runtime `assert!` despite also having `#[rustc_args_required_const]`. Invalid constants will panic in debug-like execution contexts before or during intrinsic lowering rather than being encoded.
- **Manual shuffle masks:** The nested macro shuffles are verbose and easy to misindex. A single index error would produce wrong lane selection while preserving types and often compiling cleanly.
- **Mask width correctness:** `__mmask16` must be used for 16-lane 32-bit/f32 operations, while `__mmask8` must be used for 8-lane 64-bit/f64 operations. The code generally follows this, but the density of wrappers increases copy/paste risk.
- **Type-punning with `transmute`:** Many functions rely on layout equivalence between public SIMD newtypes and internal lane vectors. This is normal for `core_arch` but tightly coupled to definitions in `x86::mod.rs`.
- **Rounding and SAE immediate semantics:** Conversion wrappers rely on `_MM_FROUND_*` constants and `constify_imm4_*` macros. Incorrect immediate filtering would change exception suppression or rounding behavior.
- **Instruction assertion drift:** Several comments indicate generated mnemonics differ from Intel's named instruction (`should be ...`). These are test/codegen expectations rather than functional semantics, but they are fragile across compiler backends.
- **Unsigned conversion source lane types:** Unsigned conversion wrappers sometimes use signed zero vectors as intrinsic source arguments where the declared intrinsic accepts signed lane vectors for unsigned results. This appears intentional in declarations such as `vcvttps2udq(a: f32x16, src: i32x16, ...) -> u32x16`, but should be preserved carefully.

## Unresolved Cross-Chunk References

- The preceding base conversion functions, including `_mm512_cvtps_epu32` and earlier `_mm512_cvtps_epi32` variants, are outside this range but are part of the same conversion families.
- `_MM_FROUND_CUR_DIRECTION`, `_MM_FROUND_NO_EXC`, and other rounding constants are referenced here but defined elsewhere in the file or module.
- The external intrinsic declarations used by this chunk are later in `avx512f.rs`, outside the requested line range.
- The constification macro definitions are outside this source file in `core_arch/src/x86/macros.rs`.
- Public vector newtype definitions and extension methods are outside this file in the x86 module support code.
- `_mm256_setzero_ps`, `_mm256_setzero_si256`, `_mm_set1_epi64x`, `_mm256_set1_epi64x`, and other 128/256-bit helper intrinsics are called but defined elsewhere.
- The masked and zero-masked forms of `_mm512_broadcast_f64x4` start after line 11356 and are not visible in this chunk.
- Later blend/logic wrappers after the broadcast section are outside this range and continue the same mask/select conventions.
