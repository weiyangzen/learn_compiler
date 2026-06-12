# Chunk Research: chunk_4be880c00f95_0012

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 60126-62626

## Scope

This chunk is the final slice of `avx512f.rs` and is inside the `#[cfg(test)] mod tests` module that begins earlier in the file. It contains AVX-512F runtime/const tests for scalar `ss`/`sd` operations, rounding variants, masked and zero-masked scalar forms, 32-bit scalar conversion forms, selected 512-bit extraction/shuffle helpers, and the final masked `expandloadu` tests. The chunk ends with the closing brace for the test module and source file.

## APIs Covered

- Scalar round/scale tests:
  - `_mm_maskz_roundscale_ss`, `_mm_roundscale_sd`, `_mm_mask_roundscale_sd`, `_mm_maskz_roundscale_sd`.
  - `_mm_scalef_ss`, `_mm_mask_scalef_ss`, `_mm_maskz_scalef_ss`.
  - `_mm_scalef_sd`, `_mm_mask_scalef_sd`, `_mm_maskz_scalef_sd`.
- Scalar fused multiply-add/subtract tests:
  - Mask and maskz forms for `_mm_*_fmadd_ss/sd`, `_mm_*_fmsub_ss/sd`, `_mm_*_fnmadd_ss/sd`, and `_mm_*_fnmsub_ss/sd`.
  - Mask3 forms where the masked-off value is expected to come from the third operand.
  - Round-control variants using `_MM_FROUND_TO_NEAREST_INT | _MM_FROUND_NO_EXC`.
- Scalar arithmetic with explicit rounding:
  - `_mm_add_round_ss/sd`, `_mm_sub_round_ss/sd`, `_mm_mul_round_ss/sd`, `_mm_div_round_ss/sd`.
  - Mask and maskz variants for each operation.
- Scalar min/max/sqrt/getexp/getmant/roundscale/scalef with explicit rounding:
  - `_mm_max_round_ss/sd`, `_mm_min_round_ss/sd`, `_mm_sqrt_round_ss/sd`, `_mm_getexp_round_ss/sd`, `_mm_getmant_round_ss/sd`, `_mm_roundscale_round_ss/sd`, `_mm_scalef_round_ss/sd`.
  - Mask and maskz variants.
- Fixup immediate tests:
  - `_mm_fixupimm_ss/sd`, `_mm_mask_fixupimm_ss/sd`, `_mm_maskz_fixupimm_ss/sd`.
  - `_mm_fixupimm_round_ss/sd`, `_mm_mask_fixupimm_round_ss/sd`, `_mm_maskz_fixupimm_round_ss/sd`.
- Scalar conversion tests:
  - Masked `ss`/`sd` cross-conversions: `_mm_mask_cvtss_sd`, `_mm_maskz_cvtss_sd`, `_mm_mask_cvtsd_ss`, `_mm_maskz_cvtsd_ss`.
  - Rounded cross-conversions: `_mm_cvt_roundss_sd`, `_mm_mask_cvt_roundss_sd`, `_mm_maskz_cvt_roundss_sd`, `_mm_cvt_roundsd_ss`, `_mm_mask_cvt_roundsd_ss`, `_mm_maskz_cvt_roundsd_ss`.
  - Float-to-integer conversion aliases and unsigned variants: `_mm_cvt_roundss_si32`, `_mm_cvt_roundss_i32`, `_mm_cvt_roundss_u32`, `_mm_cvtss_i32`, `_mm_cvtss_u32`, `_mm_cvt_roundsd_si32`, `_mm_cvt_roundsd_i32`, `_mm_cvt_roundsd_u32`, `_mm_cvtsd_i32`, `_mm_cvtsd_u32`.
  - Integer-to-float scalar insertions: `_mm_cvt_roundi32_ss`, `_mm_cvt_roundsi32_ss`, `_mm_cvt_roundu32_ss`, `_mm_cvti32_ss`, `_mm_cvti32_sd`, `_mm_cvtu32_ss`, `_mm_cvtu32_sd`.
  - Truncating conversions: `_mm_cvtt_roundss_si32`, `_mm_cvtt_roundss_i32`, `_mm_cvtt_roundss_u32`, `_mm_cvttss_i32`, `_mm_cvttss_u32`, `_mm_cvtt_roundsd_si32`, `_mm_cvtt_roundsd_i32`, `_mm_cvtt_roundsd_u32`, `_mm_cvttsd_i32`, `_mm_cvttsd_u32`.
- Compare/extract/shuffle tests:
  - `_mm_comi_round_ss`, `_mm_comi_round_sd`.
  - `_mm512_cvtsi512_si32`, `_mm512_cvtss_f32`, `_mm512_cvtsd_f64`.
  - `_mm512_shuffle_pd`, `_mm512_mask_shuffle_pd`, `_mm512_maskz_shuffle_pd`.
- Masked expand-load tests:
  - 512-bit AVX-512F forms for `epi32`, `epi64`, `ps`, and `pd`.
  - 256-bit and 128-bit AVX-512VL forms for the same element families.
  - Each family tests both merge-masked `_mask_expandloadu_*` and zero-masked `_maskz_expandloadu_*` forms where available in this chunk.

## Control Flow

The control flow is flat test execution. Each item is a standalone `#[simd_test(enable = "...")]` function that constructs input vectors, calls one intrinsic, constructs the expected result, and compares with an assertion helper or scalar `assert_eq!`.

The dominant pattern is:

1. Build vector inputs with `_mm_set*`, `_mm256_set*`, or `_mm512_set*`.
2. Call the intrinsic once with a zero mask to verify source preservation or zeroing.
3. Call the same intrinsic with an all-lanes mask to verify the active operation.
4. Compare with typed equality helpers such as `assert_eq_m128`, `assert_eq_m128d`, `assert_eq_m128i`, `assert_eq_m256*`, or `assert_eq_m512*`.

For scalar `ss` and `sd` intrinsics, expected vectors intentionally preserve upper lanes from the pass-through operand while changing only the low scalar element. For mask3 FMA-family forms, masked-off results come from the third operand, and the tests encode that distinction directly.

The expand-load tests use mask bit patterns to verify that only active lanes consume consecutive memory elements. Inactive lanes keep `src` for merge-masked forms or become zero for maskz forms. Pointer operands are wrapped in `black_box` and passed through `unsafe` calls.

## State and Data

There is no persistent module state in this chunk. Test-local state consists of:

- Vector operands `a`, `b`, `c`, and `src`.
- Mask literals such as `0`, `0b11111111`, `0b11101000`, and `0b11101000_11001010`.
- Immediate const generics for rounding, mantissa normalization/sign mode, fixup control, shuffle control, and comparison predicates.
- Stack or static slice literals used as expand-load sources.

Important data semantics visible in the expected values:

- Masked-off scalar lanes preserve the old scalar element for merge-masked forms.
- Maskz scalar forms zero the low scalar element when the relevant mask bit is clear while retaining upper lanes according to scalar intrinsic semantics.
- Rounded float-to-int conversion tests intentionally cover negative fractional values. Unsigned conversions from negative inputs expect `u32::MAX`, matching hardware invalid-result behavior under the tested mode.
- Fixup tests use `f32::NAN`/`f64::NAN`, maximum finite float values, and immediate `5` to verify special-case replacement with `-0.0`.
- Expand-load expected vectors encode compressed memory consumption order, not direct lane-indexed loads.

## Dependencies

This chunk depends on test scaffolding declared earlier in the same file:

- The enclosing `mod tests`, `stdarch_test::simd_test`, and imports from `core_arch`.
- Equality helpers for each vector width and element type.
- Constructors, constants, and intrinsic definitions defined earlier in `avx512f.rs` or imported through the x86/x86_64 architecture modules.
- `crate::hint::black_box` for preventing pointer-load tests from being optimized into less realistic forms.

Feature-gating dependencies are explicit in each test:

- Most tests require `#[simd_test(enable = "avx512f")]`.
- 128-bit and 256-bit expand-load tests require `#[simd_test(enable = "avx512f,avx512vl")]`.

The intrinsic APIs being tested are defined outside this chunk, so this chunk validates behavior but does not expose new public APIs itself.

## Risks and Edge Cases

- The requested line range starts in the middle of `test_mm_mask_roundscale_ss`; lines 60126-60128 only cover the second assertion of that test. Full understanding of that test requires the immediately preceding chunk.
- Many tests use all-lanes masks such as `0b11111111` even for scalar operations where only the low mask bit is semantically relevant. This is useful coverage for "active" behavior but does not distinguish high mask bits.
- Expected `u32::MAX` results for negative float-to-unsigned conversions are architecture/instruction-semantics sensitive and rely on the selected rounding/exception modes.
- `-0.0` expectations in fixup tests are sign-sensitive. Assertion helpers must preserve or intentionally compare signed-zero semantics for those checks to be meaningful.
- The unsafe expand-load calls depend on the mask consuming no more elements than the backing slice contains. The masks chosen in this chunk appear sized to the number of active lanes, but changes to masks or expected order could silently create out-of-bounds reads.
- AVX-512VL tests expand the dependency surface beyond base AVX-512F. On machines or runners without AVX-512VL, those tests must be skipped by `simd_test` feature dispatch.
- This chunk closes the test module and file. Any missing brace or conditional-compilation mismatch before this chunk can affect all tests here.

## Unresolved Cross-Chunk References

- The beginning of `test_mm_mask_roundscale_ss` is in the previous chunk; this chunk starts at its final expected value and assertion.
- The definitions of all tested intrinsics, constants, vector aliases, and helper assertion functions are earlier in `avx512f.rs` or in shared `core_arch` test infrastructure.
- The behavior of `#[simd_test]`, especially CPU-feature dispatch and skip behavior, is external to this source chunk.
- Earlier chunks contain corresponding packed/vector tests for many of the same intrinsic families. This chunk appears to finish the scalar and tail coverage, but whole-file synthesis should correlate these tests with the actual intrinsic definitions and earlier packed variants.
