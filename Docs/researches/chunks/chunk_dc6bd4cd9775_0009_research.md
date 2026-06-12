# Chunk Research: chunk_dc6bd4cd9775_0009

Source: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`, lines 40577-45933.

## Scope

This chunk covers the tail of a scalar AVX-512 max wrapper, a long set of public AVX-512F scalar floating-point wrappers with rounding, SAE, masking, conversion, fixup, FMA, comparison, and immediate-control APIs, the public constants for comparison/mantissa/permutation enums, the latter part of the module's LLVM intrinsic declaration block, and the beginning of the `#[cfg(test)]` test module. The line range starts mid-function at line 40577 and ends inside the test module, so both boundaries depend on adjacent chunks.

## APIs

The public APIs in this chunk are all stable under `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]` and generally require `#[target_feature(enable = "avx512f")]`.

- Lines 40592-40743 expose masked and maskz scalar max/min wrappers for lower `sd`/`ss` lanes: `_mm_mask_max_round_sd`, `_mm_maskz_max_round_sd`, `_mm_min_round_ss`, `_mm_mask_min_round_ss`, `_mm_maskz_min_round_ss`, `_mm_min_round_sd`, `_mm_mask_min_round_sd`, `_mm_maskz_min_round_sd`.
- Lines 40768-40888 expose scalar square-root wrappers with explicit `ROUNDING`: `_mm_sqrt_round_ss`, `_mm_mask_sqrt_round_ss`, `_mm_maskz_sqrt_round_ss`, and `sd` equivalents.
- Lines 40908-41015 expose scalar exponent extraction wrappers with `SAE`: `_mm_getexp_round_ss`, `_mm_mask_getexp_round_ss`, `_mm_maskz_getexp_round_ss`, and `sd` equivalents.
- Lines 41043-41235 expose scalar mantissa normalization wrappers parameterized by `NORM`, `SIGN`, and `SAE`: `_mm_getmant_round_ss`, `_mm_mask_getmant_round_ss`, `_mm_maskz_getmant_round_ss`, and `sd` equivalents.
- Lines 41270-41416 expose scalar roundscale wrappers parameterized by `IMM8` and `SAE` for `ss` and `sd`, including mask and maskz forms.
- Lines 41446-41582 expose scalar `scalef` wrappers parameterized by `ROUNDING` for `ss` and `sd`, including mask and maskz forms.
- Lines 41611-42616 expose scalar rounded fused multiply-add/subtract families for `ss` and `sd`: `_mm_fmadd_round_*`, `_mm_fmsub_round_*`, `_mm_fnmadd_round_*`, `_mm_fnmsub_round_*`, plus `_mask`, `_maskz`, and `_mask3` variants.
- Lines 42644-42929 expose `_mm_fixupimm_*` and `_mm_fixupimm_round_*` wrappers for `ss` and `sd`, including mask and maskz forms, parameterized by `IMM8` and optionally `SAE`.
- Lines 42955-43155 expose masked scalar float conversion wrappers between `ss` and `sd`, including rounding/SAE forms: `_mm_mask_cvtss_sd`, `_mm_maskz_cvtss_sd`, `_mm_mask_cvtsd_ss`, `_mm_maskz_cvtsd_ss`, `_mm_cvt_roundss_sd`, `_mm_mask_cvt_roundss_sd`, `_mm_maskz_cvt_roundss_sd`, `_mm_cvt_roundsd_ss`, `_mm_mask_cvt_roundsd_ss`, `_mm_maskz_cvt_roundsd_ss`.
- Lines 43179-43584 expose scalar float-to-`i32`/`u32` conversion and truncating conversion wrappers, with aliases such as `_mm_cvt_roundss_si32` and `_mm_cvt_roundss_i32`, plus default-rounding forms like `_mm_cvtss_i32`, `_mm_cvttss_i32`, `_mm_cvtsd_i32`, and unsigned variants.
- Lines 43356-43611 expose integer-to-scalar-float conversion wrappers. The rounded signed/unsigned single-precision forms call LLVM intrinsics, while `_mm_cvti32_ss`, `_mm_cvti32_sd`, `_mm_cvtu32_ss`, and `_mm_cvtu32_sd` are `pub const fn` wrappers using Rust casts and `simd_insert!`.
- Lines 43627-43646 expose `_mm_comi_round_ss` and `_mm_comi_round_sd`, parameterized by comparison immediate `IMM5` and `SAE`.
- Lines 43658-43702 define public comparison and mantissa-control constants: `_MM_CMPINT_*`, `_MM_MANT_NORM_*`, and `_MM_MANT_SIGN_*`.
- Lines 43705-44354 define the `_MM_PERM_*` public constants, enumerating all four-symbol lane-selection immediates from `AAAA` through `DDDD` with values `0x00` through `0xFF`.
- Lines 44362-45051 are `extern "C"` declarations for LLVM x86 AVX-512 intrinsics. This segment includes reciprocal/rsqrt, vector float/int conversions, half conversions, narrowing moves and narrowing stores, gather/scatter, compare, shifts, permutations, compress/expand, scalar rounded arithmetic, scalar min/max/sqrt/getexp/getmant, scalar reciprocal/rsqrt, roundscale/scalef, scalar rounded FMA, fixupimm, scalar conversion, `vcomi`, and expand-load intrinsic symbols.
- Lines 45056-45933 start `mod tests` and include tests for earlier public APIs: abs, masked move, add, sub, and multiply families for `m512`, `m256`, and `m128` forms. These tests are not primarily for the public APIs introduced earlier in this exact chunk, but they share the module's test infrastructure.

## Control Flow

Most wrappers follow a mechanical control-flow pattern:

1. Enter a safe public intrinsic wrapper marked `#[target_feature(enable = "avx512f")]`.
2. Validate const-generic immediate operands with macros such as `static_assert_sae!`, `static_assert_rounding!`, `static_assert_mantissas_sae!`, or `static_assert_uimm_bits!`.
3. Convert public SIMD wrapper types to compiler vector types with methods such as `as_f32x4()` and `as_f64x2()`.
4. Call a private `extern "C"` LLVM intrinsic declaration.
5. Convert the compiler vector result back to the public type with `transmute`, or insert a scalar lane with `simd_insert!`.

Mask control is consistently lane-0 oriented for scalar `ss`/`sd` operations. Unmasked forms typically use `0b1` or `0b11111111` masks with a zero source vector. Masked forms pass a caller-supplied `src` vector and mask `k`. Maskz forms pass a zero source vector and mask `k`, producing zero when the low mask bit is clear. For scalar operations, upper lanes are intentionally preserved from the documented source operand (`a`, `src`, or `c` depending on intrinsic form).

The FMA families are the main deviation from direct vector intrinsic calls. They extract lane 0 from input vectors with `simd_extract!`, manipulate signs for `fmsub`, `fnmadd`, and `fnmsub`, call `vfmaddssround` or `vfmaddsdround`, and insert the result into the appropriate destination vector. Mask variants branch on `(k & 0b00000001) != 0`; when the bit is clear, `_mask` variants preserve the current low lane of `a`, `_maskz` variants use `0.`, and `_mask3` variants preserve the low lane of `c`.

The conversion wrappers split into several patterns. Float-to-int and truncating forms directly call `vcvt*` or `vcvtt*` LLVM intrinsics with either a const rounding/SAE value or `_MM_FROUND_CUR_DIRECTION`. Rounded integer-to-float single-precision forms call LLVM intrinsics. The non-rounded const forms for signed/unsigned integer insertion use Rust scalar casts to `f32`/`f64` followed by `simd_insert!`.

The test section uses `#[simd_test(enable = "...")]` functions. Each test constructs vectors with `_mm*_set*` helpers, calls the intrinsic under test, and compares with `assert_eq_m512`, `assert_eq_m512i`, `assert_eq_m256`, `assert_eq_m256i`, `assert_eq_m128`, or `assert_eq_m128i`.

## State and Data

There is no mutable module-level state in this chunk. State is limited to local variables inside wrappers and test functions.

Important local data conventions:

- `src` is the merge value for writemask forms.
- `k` is an AVX-512 mask (`__mmask8` in these scalar APIs); only low bit 0 affects scalar low-lane results.
- Zero-mask forms use typed zero vectors such as `f32x4::ZERO`, `f64x2::ZERO`, `_mm_setzero_ps()`, and `_mm_setzero_pd()`.
- `IMM8`, `IMM5`, `NORM`, `SIGN`, `SAE`, and `ROUNDING` are const-generic immediate operands checked before intrinsic calls.
- Mantissa control combines `SIGN` and `NORM` as `SIGN << 2 | NORM`.
- FMA local variables (`fmadd`, `fmsub`, `fnmadd`, `fnmsub`) model lane-0 state before reinsertion.

The public constants define immediate values used by other wrappers and callers:

- `_MM_CMPINT_*` maps comparison predicates to `0x00..0x07`.
- `_MM_MANT_NORM_*` and `_MM_MANT_SIGN_*` map mantissa interval/sign policy values.
- `_MM_PERM_*` maps every 4-lane A/B/C/D permutation selector to its 8-bit immediate value.

## Dependencies

This chunk depends on definitions and macros outside the visible range:

- Public SIMD types and masks: `__m128`, `__m128d`, `__m128i`, `__mmask8`, and the wider test types.
- Compiler vector aliases and constants: `f32x4`, `f64x2`, `i32x4`, `i64x2`, `f32x16`, `f64x8`, and related vector types used by `extern` declarations.
- Utility macros and functions: `static_assert_sae!`, `static_assert_rounding!`, `static_assert_mantissas_sae!`, `static_assert_uimm_bits!`, `simd_extract!`, `simd_insert!`, `transmute`, `_mm_setzero_ps`, `_mm_setzero_pd`.
- Const type aliases or enum aliases: `_MM_MANTISSA_NORM_ENUM`, `_MM_MANTISSA_SIGN_ENUM`, `_MM_PERM_ENUM`, `_MM_CMPINT_ENUM`.
- Rounding constants such as `_MM_FROUND_CUR_DIRECTION` and `_MM_FROUND_NO_EXC`.
- LLVM x86 intrinsic symbols named by `#[link_name = "..."]`; Rust wrapper correctness depends on these signatures exactly matching LLVM's expected vector widths, mask widths, and immediate operands.
- Test dependencies: `stdarch_test::simd_test`, `crate::core_arch::assert_eq_const`, `crate::core_arch::x86::*`, `crate::hint::black_box`, `crate::mem`, and assertion helpers from other parts of the file.

## Risks and Edge Cases

- The line range begins mid-wrapper. The preceding chunk owns the start of the unmasked `_mm_max_round_sd` implementation, but this chunk sees its closing body and therefore depends on that boundary for complete API accounting.
- Most wrappers are safe functions that contain `unsafe` implementation blocks. Soundness relies on the `#[target_feature]` call contract, correct LLVM intrinsic signatures, and faithful bitcasting between public SIMD types and internal vector types.
- Const-immediate validation is critical. Missing or overly broad `static_assert_*` checks could allow invalid immediates that LLVM expects to be compile-time constants in a narrow range.
- Scalar mask handling uses only bit 0. Incorrect mask constants such as `0b11111111` still behave as intended for low-lane operations, but the distinction between `0b1` and all-lane masks can obscure scalar intent.
- FMA wrappers manually emulate subtraction and negated multiplication by sign-flipping scalar operands before calling rounded fused multiply-add. This concentrates semantic risk in the sign manipulation and in preserving the documented upper-lane source for `_mask`, `_maskz`, and `_mask3` variants.
- The `_mm_comi_round_ss` and `_mm_comi_round_sd` attributes include comments saying the asserted instruction should be `vcomiss`/`vcomisd` while the current `assert_instr` uses `vcmp`. This is an explicit local test/encoding concern visible in the chunk.
- The `pub const fn` integer-to-float insertion wrappers use Rust casts rather than the LLVM rounded conversion intrinsics. That is intentional for non-rounding forms but is a semantic distinction from the rounded wrappers.
- The very large `_MM_PERM_*` constant table is repetitive and vulnerable to copy/paste errors. The sequence appears systematic, but this chunk alone does not show type alias definitions or generation provenance.
- The `extern "C"` block contains many declarations not used by the public wrappers in this exact line range. Their correctness may be exercised by wrappers from earlier or later chunks, so unused-in-chunk declarations still carry cross-chunk risk.
- Test coverage visible at the end starts at basic abs/move/add/sub/mul tests and does not yet cover the scalar round/min/max/getexp/getmant/FMA/conversion APIs introduced earlier in this chunk. Relevant tests may be in later lines beyond this chunk.

## Unresolved Cross-Chunk References

- The function body fragment at lines 40577-40582 belongs to a public wrapper whose signature and documentation start before this chunk.
- Type aliases for `_MM_CMPINT_ENUM`, `_MM_MANTISSA_NORM_ENUM`, `_MM_MANTISSA_SIGN_ENUM`, and `_MM_PERM_ENUM` are referenced but not defined in this chunk.
- The definitions of the static assertion macros, vector aliases, SIMD public types, mask types, `simd_extract!`, `simd_insert!`, and assertion helpers are outside this chunk.
- The start of the `extern "C"` intrinsic declaration block is before line 44362, so this chunk only sees a suffix of the private intrinsic ABI surface.
- The `mod tests` section continues after line 45933, so the visible tests are only the beginning of the full AVX-512F test suite.
