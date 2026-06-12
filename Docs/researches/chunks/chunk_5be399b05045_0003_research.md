# Chunk Research: chunk_5be399b05045_0003

Source path: `sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 11357-18271

## Scope

This chunk covers the tail of the public AVX-512F intrinsic wrappers, the file-local LLVM intrinsic declarations, and the beginning/middle of the `#[cfg(test)]` test module. It starts inside the broadcast/blend/bitwise wrapper region and ends in the middle of the set-constructor tests, so both boundaries depend on adjacent chunks for full context.

## APIs Defined

### Broadcast, Blend, and Bitwise Vector Wrappers

The chunk defines masked double-lane broadcast wrappers:

- `_mm512_mask_broadcast_f64x4`
- `_mm512_maskz_broadcast_f64x4`

These call `_mm512_broadcast_f64x4` from an earlier chunk, convert to `f64x8`, and select either the broadcast result, the source vector, or a zero vector with `simd_select_bitmask`.

It defines mask blend wrappers for integer and float vectors:

- `_mm512_mask_blend_epi32`
- `_mm512_mask_blend_epi64`
- `_mm512_mask_blend_ps`
- `_mm512_mask_blend_pd`

Each uses `simd_select_bitmask(k, b, a)`, so set mask bits select `b` and clear bits select `a`.

It defines 512-bit bitwise operations and their masked forms:

- AND: `_mm512_and_epi32`, `_mm512_mask_and_epi32`, `_mm512_maskz_and_epi32`, `_mm512_and_epi64`, `_mm512_mask_and_epi64`, `_mm512_maskz_and_epi64`, `_mm512_and_si512`
- OR: `_mm512_or_epi32`, `_mm512_mask_or_epi32`, `_mm512_maskz_or_epi32`, `_mm512_or_epi64`, `_mm512_mask_or_epi64`, `_mm512_maskz_or_epi64`, `_mm512_or_si512`
- XOR: `_mm512_xor_epi32`, `_mm512_mask_xor_epi32`, `_mm512_maskz_xor_epi32`, `_mm512_xor_epi64`, `_mm512_mask_xor_epi64`, `_mm512_maskz_xor_epi64`, `_mm512_xor_si512`
- ANDNOT: `_mm512_andnot_epi32`, `_mm512_mask_andnot_epi32`, `_mm512_maskz_andnot_epi32`, `_mm512_andnot_epi64`, `_mm512_mask_andnot_epi64`, `_mm512_maskz_andnot_epi64`, `_mm512_andnot_si512`

The base operations use portable SIMD bitwise helpers (`simd_and`, `simd_or`, `simd_xor`) after lane reinterpretation. Masked variants compute the base operation, then select between result/source or result/zero. ANDNOT is synthesized as `(a xor all_ones) & b` using `_mm512_set1_epi32` or `_mm512_set1_epi64`.

### Mask Register Helpers

The chunk defines 16-bit AVX-512 mask operations:

- `_kand_mask16`, `_mm512_kand`
- `_kor_mask16`, `_mm512_kor`
- `_kxor_mask16`, `_mm512_kxor`
- `_knot_mask16`, `_mm512_knot`
- `_kandn_mask16`, `_mm512_kandn`
- `_kxnor_mask16`, `_mm512_kxnor`
- `_mm512_kmov`

These are implemented with ordinary Rust integer operators on `__mmask16`, then `transmute` back to the mask type. The comments note that tests expect regular scalar instructions rather than AVX-512 `k*` instructions for several helpers.

### Constructors, Loads, Stores, and Undefined Values

The chunk defines vector constructors:

- `_mm512_set_ps`, `_mm512_setr_ps`, `_mm512_set1_ps`
- `_mm512_set_pd`, `_mm512_setr_pd`, `_mm512_set1_pd`
- `_mm512_set_epi32`, `_mm512_set1_epi32`, `_mm512_set1_epi64`

`setr` constructors build lane vectors in forward order with `f32x16::new` or `f64x8::new`. Non-`r` constructors reverse their arguments by forwarding to the `setr` form. Splat constructors use `f32x16::splat`, `f64x8::splat`, `i32x16::splat`, or `i64x8::splat`.

The chunk also defines:

- `_mm512_undefined_pd`
- `_mm512_undefined_ps`
- `_mm512_loadu_pd`
- `_mm512_storeu_pd`
- `_mm512_loadu_ps`
- `_mm512_storeu_ps`

The undefined-value intrinsics return zero splats rather than actual undefined data. Unaligned loads/stores use `ptr::read_unaligned` and `ptr::write_unaligned` on raw pointers cast to `__m512d` or `__m512`.

### Floating-Point Compare Mask APIs

The chunk defines comparison wrappers for packed `__m512` and `__m512d` values, plus scalar low-lane `__m128`/`__m128d` forms.

For single-precision vectors:

- Named predicates: `_mm512_cmplt_ps_mask`, `_mm512_mask_cmplt_ps_mask`, `_mm512_cmpnlt_ps_mask`, `_mm512_mask_cmpnlt_ps_mask`, `_mm512_cmple_ps_mask`, `_mm512_mask_cmple_ps_mask`, `_mm512_cmpnle_ps_mask`, `_mm512_mask_cmpnle_ps_mask`, `_mm512_cmpeq_ps_mask`, `_mm512_mask_cmpeq_ps_mask`, `_mm512_cmpneq_ps_mask`, `_mm512_mask_cmpneq_ps_mask`, `_mm512_cmpord_ps_mask`, `_mm512_mask_cmpord_ps_mask`, `_mm512_cmpunord_ps_mask`, `_mm512_mask_cmpunord_ps_mask`
- Generic immediate forms: `_mm512_cmp_ps_mask`, `_mm512_mask_cmp_ps_mask`, `_mm512_cmp_round_ps_mask`, `_mm512_mask_cmp_round_ps_mask`

For double-precision vectors:

- Named predicates: `_mm512_cmplt_pd_mask`, `_mm512_mask_cmplt_pd_mask`, `_mm512_cmpnlt_pd_mask`, `_mm512_mask_cmpnlt_pd_mask`, `_mm512_cmple_pd_mask`, `_mm512_mask_cmple_pd_mask`, `_mm512_cmpnle_pd_mask`, `_mm512_mask_cmpnle_pd_mask`, `_mm512_cmpeq_pd_mask`, `_mm512_mask_cmpeq_pd_mask`, `_mm512_cmpneq_pd_mask`, `_mm512_mask_cmpneq_pd_mask`, `_mm512_cmpord_pd_mask`, `_mm512_mask_cmpord_pd_mask`, `_mm512_cmpunord_pd_mask`, `_mm512_mask_cmpunord_pd_mask`
- Generic immediate forms: `_mm512_cmp_pd_mask`, `_mm512_mask_cmp_pd_mask`, `_mm512_cmp_round_pd_mask`, `_mm512_mask_cmp_round_pd_mask`

For scalar low-lane comparisons:

- `_mm_cmp_ss_mask`, `_mm_mask_cmp_ss_mask`, `_mm_cmp_round_ss_mask`, `_mm_mask_cmp_round_ss_mask`
- `_mm_cmp_sd_mask`, `_mm_mask_cmp_sd_mask`, `_mm_cmp_round_sd_mask`, `_mm_mask_cmp_round_sd_mask`

Named wrappers are thin delegates to the generic forms with `_CMP_*` constants. Generic forms require constant immediate operands with `#[rustc_args_required_const]` and use `constify_imm5!` or `constify_imm5_sae!` to call LLVM intrinsics `vcmpps`, `vcmppd`, `vcmpss`, and `vcmpsd`.

### Integer Compare Mask APIs

The chunk defines unsigned and signed integer comparison masks for 32-bit and 64-bit lanes.

Unsigned 32-bit:

- `_mm512_cmplt_epu32_mask`, `_mm512_mask_cmplt_epu32_mask`
- `_mm512_cmpgt_epu32_mask`, `_mm512_mask_cmpgt_epu32_mask`
- `_mm512_cmple_epu32_mask`, `_mm512_mask_cmple_epu32_mask`
- `_mm512_cmpge_epu32_mask`, `_mm512_mask_cmpge_epu32_mask`
- `_mm512_cmpeq_epu32_mask`, `_mm512_mask_cmpeq_epu32_mask`
- `_mm512_cmpneq_epu32_mask`, `_mm512_mask_cmpneq_epu32_mask`
- `_mm512_cmp_epu32_mask`, `_mm512_mask_cmp_epu32_mask`

Signed 32-bit:

- `_mm512_cmplt_epi32_mask`, `_mm512_mask_cmplt_epi32_mask`
- `_mm512_cmpgt_epi32_mask`, `_mm512_mask_cmpgt_epi32_mask`
- `_mm512_cmple_epi32_mask`, `_mm512_mask_cmple_epi32_mask`
- `_mm512_cmpge_epi32_mask`, `_mm512_mask_cmpge_epi32_mask`
- `_mm512_cmpeq_epi32_mask`, `_mm512_mask_cmpeq_epi32_mask`
- `_mm512_cmpneq_epi32_mask`, `_mm512_mask_cmpneq_epi32_mask`
- `_mm512_cmp_epi32_mask`, `_mm512_mask_cmp_epi32_mask`

Unsigned 64-bit:

- `_mm512_cmplt_epu64_mask`, `_mm512_mask_cmplt_epu64_mask`
- `_mm512_cmpgt_epu64_mask`, `_mm512_mask_cmpgt_epu64_mask`
- `_mm512_cmple_epu64_mask`, `_mm512_mask_cmple_epu64_mask`
- `_mm512_cmpge_epu64_mask`, `_mm512_mask_cmpge_epu64_mask`
- `_mm512_cmpeq_epu64_mask`, `_mm512_mask_cmpeq_epu64_mask`
- `_mm512_cmpneq_epu64_mask`, `_mm512_mask_cmpneq_epu64_mask`
- `_mm512_cmp_epu64_mask`, `_mm512_mask_cmp_epu64_mask`

Signed 64-bit:

- `_mm512_cmplt_epi64_mask`, `_mm512_mask_cmplt_epi64_mask`
- `_mm512_cmpgt_epi64_mask`, `_mm512_mask_cmpgt_epi64_mask`
- `_mm512_cmple_epi64_mask`, `_mm512_mask_cmple_epi64_mask`
- `_mm512_cmpge_epi64_mask`, `_mm512_mask_cmpge_epi64_mask`
- `_mm512_cmpeq_epi64_mask`, `_mm512_mask_cmpeq_epi64_mask`
- `_mm512_cmpneq_epi64_mask`, `_mm512_mask_cmpneq_epi64_mask`
- `_mm512_cmp_epi64_mask`, `_mm512_mask_cmp_epi64_mask`

Direct named comparison wrappers mostly use portable SIMD comparisons (`simd_lt`, `simd_gt`, `simd_le`, `simd_ge`, `simd_eq`, `simd_ne`) followed by `simd_bitmask`. Masked named wrappers compute the unmasked mask and bitwise-AND it with `m`. Generic immediate forms call LLVM `vpcmpud`, `vpcmpd`, `vpcmpuq`, or `vpcmpq` through `constify_imm3!`.

### Constants

The chunk defines comparison, mantissa, and permutation constants:

- `_MM_CMPINT_*` values from `0x00` through `0x07`
- `_MM_MANT_NORM_*` normalization mode constants
- `_MM_MANT_SIGN_*` sign-control constants
- Full `_MM_PERM_*` table from `_MM_PERM_AAAA = 0x00` through `_MM_PERM_DDDD = 0xFF`

The permutation constants encode all four-symbol A/B/C/D lane-selection combinations and are likely consumed by permutation APIs outside this chunk.

### LLVM Intrinsic Declarations

The chunk declares an `#[allow(improper_ctypes)] extern "C"` block mapping Rust functions to LLVM x86 AVX-512 intrinsic symbols. Categories include:

- 32-bit multiply to 64-bit lanes: `vpmuldq`, `vpmuludq`
- Integer min/max: `vpmaxsd`, `vpmaxsq`, `vpminsd`, `vpminsq`, `vpmaxud`, `vpmaxuq`, `vpminud`, `vpminuq`
- Floating arithmetic and math: `vsqrtps`, `vsqrtpd`, `vaddps`, `vaddpd`, `vsubps`, `vsubpd`, `vmulps`, `vmulpd`, `vdivps`, `vdivpd`, `vmaxps`, `vmaxpd`, `vminps`, `vminpd`
- FMA variants: `vfmadd132ps`, `vfmadd132pd`, `vfmaddsub213ps`, `vfmaddsub213pd`
- Exponent/mantissa/approximate reciprocal: `vgetexpps`, `vgetexppd`, `vgetmantps`, `vgetmantpd`, `vrcp14ps`, `vrcp14pd`, `vrsqrt14ps`, `vrsqrt14pd`
- Float/integer conversions: `vcvtps2dq`, `vcvtps2udq`, `vcvtps2pd`, `vcvttps2dq`, `vcvttps2udq`, `vcvttpd2dq`, `vcvttpd2udq`
- Gather/scatter: `vgather*`, `vpgather*`, `vscatter*`, `vpscatter*`
- Compare masks: `vcmpss`, `vcmpsd`, `vcmpps`, `vcmppd`, `vpcmpuq`, `vpcmpq`, `vpcmpud`, `vpcmpd`
- Rotates, shifts, and permutations: `vprold`, `vprord`, `vprolq`, `vprorq`, variable rotate forms, logical/arithmetic shift forms, `vpermilps`, `vpermilpd`, `vpermd`, `vpermq`, `vpermps`, `vpermpd`, `vpermi2d`, `vpermi2q`, `vpermi2ps`, `vpermi2pd`

Many of these declarations support wrappers defined in earlier or later chunks, not only wrappers visible here.

## Control Flow and Implementation Patterns

Most public APIs are single-expression wrappers. Common flows are:

- Convert architectural wrapper types (`__m512`, `__m512d`, `__m512i`) into lane vectors using `as_f32x16`, `as_f64x8`, `as_i32x16`, `as_i64x8`, `as_u32x16`, or `as_u64x8`.
- Perform a portable SIMD operation or call a file-local LLVM intrinsic.
- Convert back to the public architectural type with `transmute`.
- For merge-masked operations, select between computed value and `src`.
- For zero-masked operations, select between computed value and zero.
- For mask-result operations, return a mask integer directly or after `transmute`.

Immediate-controlled APIs define a local `macro_rules! call` and dispatch via `constify_imm3!`, `constify_imm5!`, or `constify_imm5_sae!`. This enforces compile-time constant operands while keeping one public Rust function body per intrinsic.

The test module uses many independent `#[simd_test(enable = "avx512f")]` functions. Each test constructs vectors with the public constructors, calls one intrinsic or intrinsic family, and compares results with `assert_eq_m512`, `assert_eq_m512i`, `assert_eq!`, or full slice comparison for scatter tests.

## State and Data

There is no persistent runtime state. All intrinsic wrappers are pure with respect to Rust-visible state except:

- Load/store wrappers dereference caller-provided raw pointers.
- Gather/scatter tests exercise memory access through arrays and raw pointer casts.
- Scatter intrinsic declarations represent side-effecting writes.

The main state-like entities are lane masks (`__mmask8`, `__mmask16`) and immediate constants. Mask semantics are consistently lane-local: masked APIs either preserve `src`, zero inactive lanes, or AND a computed result mask with the incoming mask.

Tests allocate local arrays for gather/scatter and fill expected arrays by index. Floating-point tests rely on exact expected bit-level results for selected operations and rounding modes.

## Dependencies

Visible dependencies include:

- Public SIMD wrapper types: `__m512`, `__m512d`, `__m512i`, `__m256d`, `__m128`, `__m128d`, `__mmask8`, `__mmask16`
- Portable SIMD lane types: `f32x16`, `f64x8`, `i32x16`, `i64x8`, `u32x16`, `u64x8`, `f32x8`, `i32x8`, `u32x8`, `i32x4`, `i64x2`
- Helper methods on SIMD wrapper types: `as_f32x16`, `as_f64x8`, `as_i32x16`, `as_i64x8`, `as_u32x16`, `as_u64x8`
- Intrinsics/helpers: `simd_select_bitmask`, `simd_and`, `simd_or`, `simd_xor`, `simd_lt`, `simd_gt`, `simd_le`, `simd_ge`, `simd_eq`, `simd_ne`, `simd_bitmask`
- Conversion and memory helpers: `transmute`, `ptr::read_unaligned`, `ptr::write_unaligned`
- Immediate dispatch macros: `constify_imm3!`, `constify_imm5!`, `constify_imm5_sae!`
- Compare and rounding constants: `_CMP_*`, `_MM_FROUND_*`, `_MM_CMPINT_ENUM`, `_MM_MANTISSA_NORM_ENUM`, `_MM_MANTISSA_SIGN_ENUM`, `_MM_PERM_ENUM`
- Test infrastructure: `stdarch_test::simd_test`, `assert_eq_m512`, `assert_eq_m512i`, `crate::core_arch::x86::*`

Several called functions are defined outside this chunk, including `_mm512_broadcast_f64x4`, `_mm512_setzero_pd`, `_mm512_setzero_ps`, `_mm512_setzero_si512`, `_mm512_setr_epi32`, numerous arithmetic/FMA/min/max/conversion/gather/scatter wrappers tested in this chunk, and assertion helpers.

## Tests Covered in This Chunk

The test module begins at line 13936. The visible tests cover:

- Absolute value for `epi32` and `ps`, including mask and maskz forms.
- Integer and floating add/sub/mul/div/min/max/sqrt and their mask/maskz forms.
- FMA families for `ps`: `fmadd`, `fmsub`, `fmaddsub`, `fmsubadd`, `fnmadd`, `fnmsub`, including mask, maskz, and mask3 variants.
- Approximate reciprocal/rsqrt, exponent, and mantissa extraction for `ps`.
- Rounding-mode variants for arithmetic, FMA, min/max, getexp/getmant, and conversions.
- `cvtps`/`cvttps` to signed/unsigned 32-bit integers with mask and maskz variants.
- 32-bit-index gather/scatter for `ps` and `epi32`.
- Floating-point compare mask APIs for `ps`, scalar `ss`, and scalar `sd`.
- Unsigned and signed 32-bit integer compare masks and generic immediate compare forms.
- Start of set-constructor tests for `_mm512_set_epi32` and `_mm512_setr_epi32`; the latter continues beyond the requested line range.

## Risks and Notable Findings

- Some `assert_instr` comments explicitly note instruction-selection mismatches: blend wrappers assert moves instead of expected `vpblendm*`, `_mm512_and_epi32` emits `vpandq` instead of `vpandd`, `_mm512_andnot_epi32` and `_mm512_andnot_epi64` comments mention `vpandnq` where `vpandnd` may be expected, and mask helpers emit scalar operations instead of `k*` instructions. These may be intentional LLVM/backend limitations, but they are important for codegen expectations.
- `_mm512_mask_cmpge_epu64_mask` and `_mm512_mask_cmpge_epi64_mask` call `_mm512_cmpge_*_mask(b, a) & m`, swapping operands, while the unmasked `cmpge` forms use `simd_ge(a, b)`. This is semantically suspicious because `b >= a` is not equivalent to `a >= b`. It may be a bug unless compensated by an external convention not visible in this chunk.
- Several integer compare doc comments appear copy-pasted or inaccurate, for example signed `epi32` comparison docs that describe unsigned integers and double-precision docs that mention single-precision. Documentation drift can mislead API users even when implementations are correct.
- Some tests compare masks with bitwise NOT of narrower masks, e.g. `!_mm512_cmplt_ps_mask(...)`. Since mask aliases are integer types, this relies on truncation or exact type width. It is probably intended, but should be reviewed with mask type definitions.
- A few expected mask literals look width-odd, such as `0b01100000_0110000` and `0b000001010_00001010`. They may be harmless binary values, but visually they are easy to misread and could hide lane-count mistakes.
- `_mm512_undefined_ps` and `_mm512_undefined_pd` return zero splats. This is common for safe Rust behavior but differs from the conceptual "undefined" intrinsic and could affect tests or consumers expecting unconstrained values.
- Load/store wrappers are unsafe raw pointer operations. They correctly use unaligned access, but validity, dereferenceability, and aliasing remain caller obligations.
- Exact floating-point expected values are architecture/backend-sensitive for rounding-mode and approximate reciprocal/sqrt tests. These tests are tightly coupled to LLVM/x86 behavior.

## Unresolved Cross-Chunk References

- The chunk starts after prior definitions for broadcast and zero constructors. `_mm512_mask_broadcast_f64x4` and `_mm512_maskz_broadcast_f64x4` depend on `_mm512_broadcast_f64x4`, `_mm512_setzero_pd`, and type conversion helpers defined earlier.
- Many tests in lines 13944-18271 target wrappers implemented before this chunk, including arithmetic, FMA, min/max, sqrt, rcp/rsqrt, getexp/getmant, conversion, gather, and scatter wrappers.
- The `extern "C"` declarations are file-local dependencies for wrappers spread across earlier and later chunks. A merged report should connect each declaration to its public wrapper.
- The `_MM_PERM_*` constants are defined here, but the permutation APIs that consume them are outside this chunk.
- The test module continues after line 18271, starting with `test_mm512_setr_epi32` and additional constructor tests. Final coverage conclusions require the next chunk.
