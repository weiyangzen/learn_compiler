# Chunk Research: chunk_2276bd22e72e_0005

Source: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512fp16.rs`

Line range: 22172-27501

## Scope

This chunk is in the `#[cfg(test)]` test module for the x86 AVX512-FP16 implementation. It starts inside the body of `test_mm256_maskz_rsqrt_ph` and then covers the remaining AVX512-FP16 tests through the closing brace of the test module. The code does not define the public intrinsics themselves; it exercises them through `#[simd_test]` functions and `const fn` compile-time tests.

The tested API surface is broad:

- Reciprocal square root and square root half-precision operations: `rsqrt`, `sqrt`, and scalar-half `*_sh` forms.
- Half-precision min/max, exponent/mantissa extraction, rounding scale, scale-by-exponent, and reduction operations.
- Horizontal reductions: add, multiply, min, and max over `__m128h`, `__m256h`, and `__m512h`.
- Floating-point classification mask tests for packed and scalar half values.
- Masked blend, permutex2var, and permutexvar operations for half vectors.
- Integer-to-half conversions for signed and unsigned 16/32/64-bit integer vectors and scalar 32-bit integers.
- Single/double precision float to half conversions, scalar `ss/sd` to scalar-half conversions, and half-to-float/half-to-double conversions.
- Half-to-integer conversions, including rounded and truncating (`cvtt`) variants for signed and unsigned 16/32/64-bit outputs.
- Extract/insert helpers for low half or low 16-bit integer values: `_mm_cvtsh_h`, `_mm256_cvtsh_h`, `_mm512_cvtsh_h`, `_mm_cvtsi128_si16`, and `_mm_cvtsi16_si128`.

## APIs and Behavior

### Test Harness Shape

Every runtime test is annotated with `#[simd_test(enable = "...")]`, with most 128-bit and 256-bit packed tests requiring `avx512fp16,avx512vl`, and 512-bit-only tests usually requiring `avx512fp16`. A smaller set of scalar conversion tests use only `avx512fp16` even when they operate on `__m128h` operands.

Assertions use helper functions such as `assert_eq_m128h`, `assert_eq_m256h`, `assert_eq_m512h`, `assert_eq_m128i`, `assert_eq_m256i`, `assert_eq_m512i`, `assert_eq_m128`, `assert_eq_m256`, `assert_eq_m512`, `assert_eq_m128d`, `assert_eq_m256d`, and `assert_eq_m512d`. Scalar extraction tests use plain `assert_eq!`.

The chunk's first complete test starts at `test_mm512_rsqrt_ph` on line 22181. The requested range begins one function body earlier at line 22172, inside the 256-bit masked-zero reciprocal square-root packed test whose header is just outside the chunk.

### Arithmetic and Elementary Half Operations

Lines 22172-23889 validate packed and scalar-half arithmetic-style operations:

- `rsqrt`: 512-bit packed forms and 128-bit scalar-half forms compute reciprocal square root of `4.0` as `0.5`. Masked forms use alternating bit masks and either preserve `src` lanes or zero inactive lanes.
- `sqrt`: 128/256/512 packed forms and scalar-half forms compute square root of `4.0` as `2.0`. Rounded 512-bit packed and scalar-half forms use const immediates such as `{ _MM_FROUND_TO_NEAREST_INT | _MM_FROUND_NO_EXC }`.
- `max` and `min`: packed 128/256/512 and scalar-half forms compare simple `2.0`/`1.0` or `1.0`/`2.0` fixtures. Round-control variants appear for 512-bit packed and scalar-half forms.
- `getexp`: packed and scalar-half tests verify exponent extraction from `2.0`, expecting `1.0`.
- `getmant`: packed and scalar-half tests call const-generic mantissa controls such as `_MM_MANT_NORM_P75_1P5` and `_MM_MANT_SIGN_NAN`, expecting normalized mantissas around `1.0`.
- `roundscale`: packed and scalar-half forms use immediate `0` or rounded variants such as `<0, _MM_FROUND_NO_EXC>`, generally verifying unchanged exact input values.
- `scalef`: packed and scalar-half tests scale `2.0` by exponent `1.0`, expecting `4.0`.
- `reduce`: packed and scalar-half reduction-by-immediate tests use immediate `0`, with masked and zero-masked forms checked across widths.

For scalar-half `*_sh` APIs, tests consistently set `a` to a vector with meaningful higher lanes and `b` to the operand whose lane 0 is transformed. Expected vectors show that lane 0 comes from the operation while upper lanes are copied from `a`, except masked-zero lane 0 becomes zero when the mask bit is clear.

### Horizontal Reductions

Lines 23892-23984 test const and runtime horizontal reductions:

- `test_mm_reduce_add_ph`, `test_mm256_reduce_add_ph`, and `test_mm512_reduce_add_ph` sum half lanes, expecting simple totals from sequential fixtures.
- `test_mm_reduce_mul_ph`, `test_mm256_reduce_mul_ph`, and `test_mm512_reduce_mul_ph` multiply lanes.
- `test_mm_reduce_max_ph` / `min_ph` families verify maximum and minimum over all packed lanes for 128-, 256-, and 512-bit vectors.

The add/mul tests are `const fn`, so they also verify the intrinsics or wrappers are usable in the repository's expected const-evaluation context. Min/max reduction tests remain ordinary `fn`, likely because they rely on runtime SIMD behavior or assertion helpers not marked const.

### Classification, Blending, and Permutation

Lines 23988-24299 exercise non-arithmetic mask and shuffle behavior:

- `*_fpclass_ph_mask` and `*_fpclass_sh_mask` tests classify half values using immediate class selectors and compare returned mask integers. Masked forms verify pre-mask behavior by enabling only selected lanes.
- `test_mm_mask_blend_ph`, `test_mm256_mask_blend_ph`, and `test_mm512_mask_blend_ph` are `const fn` tests. They verify that alternating mask bits select between two half vectors lane-by-lane.
- `test_mm_permutex2var_ph`, `test_mm256_permutex2var_ph`, and `test_mm512_permutex2var_ph` verify two-source table permutation with explicit integer index vectors.
- `test_mm_permutexvar_ph`, `test_mm256_permutexvar_ph`, and `test_mm512_permutexvar_ph` verify one-source index-driven permutation.

The permutation tests are sensitive to lane ordering in `_mm*_set_ph` and index-vector constructors. Their expected vectors encode the semantic mapping between Intel intrinsic lane numbering and Rust helper constructor ordering.

### Integer to Half Conversions

Lines 24306-25108 cover conversions from integer vectors or scalar integers into half-precision vectors:

- Signed integer vector conversions: `cvtepi16_ph`, `cvtepi32_ph`, and `cvtepi64_ph`, each with 128/256/512 destination-width families where applicable.
- Unsigned integer vector conversions: `cvtepu16_ph`, `cvtepu32_ph`, and `cvtepu64_ph`.
- Masked and zero-masked variants for each packed conversion family.
- Rounded 512-bit variants with names like `_mm512_cvt_roundepi16_ph`, `_mm512_mask_cvt_roundepu32_ph`, and `_mm512_maskz_cvt_roundepi64_ph`.
- Scalar integer-to-scalar-half conversions: `_mm_cvti32_sh`, `_mm_cvt_roundi32_sh`, `_mm_cvtu32_sh`, and `_mm_cvt_roundu32_sh`.

The packed tests use small positive integer fixtures so expected half values are exact (`1.0`, `2.0`, etc.). Masked forms use alternating masks and source vectors filled with distinct sentinel values, which checks merge semantics as well as conversion.

The scalar `i32/u32` conversion tests build an input half vector and verify only lane 0 changes to the converted scalar, with upper lanes preserved from the passthrough vector.

### Float/Double to Half Conversions

Lines 25111-25496 test conversion from `f32`/`f64` inputs to half vectors and scalar-half lanes:

- `cvtxps_ph` converts 32-bit floats to half vectors, with 128/256/512 source widths and masked variants.
- `cvtss_sh` and `cvt_roundss_sh` convert scalar single-precision lane 0 into scalar half lane 0.
- `cvtpd_ph` converts 64-bit floats to half vectors, with 128/256/512 source widths and masked variants.
- `cvtsd_sh` and `cvt_roundsd_sh` convert scalar double-precision lane 0 into scalar half lane 0.
- 512-bit rounded forms use `_MM_FROUND_NO_EXC`.

These tests verify exact low-magnitude conversions, mask merge/zero behavior, and scalar-half passthrough of upper half lanes.

### Half to Integer Conversions

Lines 25499-27090 cover conversions from half vectors to integer vector outputs:

- Rounded signed and unsigned 16-bit output families: `cvtph_epi16`, `cvtph_epu16`, plus 512-bit round-control variants.
- Truncating signed and unsigned 16-bit output families: `cvttph_epi16`, `cvttph_epu16`, plus 512-bit `cvtt_round` variants.
- Rounded signed and unsigned 32-bit output families: `cvtph_epi32`, `cvtph_epu32`, plus scalar `cvtsh_i32`/`cvtsh_u32` and round-control variants.
- Truncating signed and unsigned 32-bit output families: `cvttph_epi32`, `cvttph_epu32`, plus scalar `cvttsh_i32`/`cvttsh_u32` and round-control variants.
- Rounded signed and unsigned 64-bit output families: `cvtph_epi64`, `cvtph_epu64`.
- Truncating signed and unsigned 64-bit output families: `cvttph_epi64`, `cvttph_epu64`.

The expected integer vectors use `_mm_set_epi*`, `_mm256_set_epi*`, and `_mm512_set_epi*` constructors with masks that preserve source sentinel integer lanes on inactive bits or zero them in maskz forms. The fixtures are exact whole-number half values, so the tests focus on lane layout, signedness, mask behavior, and selection of truncating versus non-truncating intrinsic variants rather than rounding edge cases.

### Half to Float/Double Conversions and Scalar Extraction

Lines 27093-27459 test widening half conversions:

- `cvtxph_ps` converts half vectors to 32-bit float vectors, including 128/256/512 destination widths, merge-masked and zero-masked forms, and 512-bit round-control forms.
- `cvtsh_ss` and `cvt_roundsh_ss` convert scalar half lane 0 into scalar single-precision lane 0 while preserving upper single-precision lanes from the first operand.
- `cvtph_pd` converts half vectors to 64-bit float vectors with 128/256/512 destination widths and round-control 512-bit forms.
- `cvtsh_sd` and `cvt_roundsh_sd` convert scalar half lane 0 into scalar double-precision lane 0 while preserving the upper double lane from the first operand.

Lines 27461-27500 end the test module with `const fn` extraction/insertion checks:

- `_mm_cvtsh_h`, `_mm256_cvtsh_h`, and `_mm512_cvtsh_h` extract lane 0 as an `f16`-typed scalar value and compare to `1.0`.
- `_mm_cvtsi128_si16` extracts the low 16-bit integer lane from an `__m128i`.
- `_mm_cvtsi16_si128` inserts a 16-bit scalar into the low lane of an `__m128i` and zeroes the remaining lanes.

## Control Flow

Control flow is intentionally flat and repetitive:

- Each test constructs input vectors, calls exactly one intrinsic family member, constructs an expected result, then asserts equality.
- Masked scalar-half tests usually call the same intrinsic twice: once with mask `0` to verify merge or zero behavior, and once with mask `1` to verify active-lane operation.
- Packed masked tests use alternating masks such as `0b01010101`, `0b0101010101010101`, or `0b01010101010101010101010101010101`.
- Round-control and immediate-control intrinsics are invoked through const generics, so control values are compile-time constants rather than runtime branches.
- There are no loops, matches, helper definitions, local unsafe blocks, or data-dependent branches in this chunk.

The only chunk-boundary irregularity is that line 22172 begins after the header of `test_mm256_maskz_rsqrt_ph`; the body and assertion are visible, but the attribute and function signature are in the preceding chunk.

## State and Side Effects

The tests are side-effect-light:

- They allocate only local SIMD values and scalar temporaries.
- They call assertion helpers, which panic on mismatch.
- They depend on target-feature-gated execution through `#[simd_test]`.
- They do not mutate global state, perform memory stores through raw pointers, or call unsafe code directly in this chunk.

Architectural state is still indirectly relevant because the intrinsics being tested lower to AVX512-FP16 instructions. Round-control variants explicitly suppress exceptions with `_MM_FROUND_NO_EXC` or combine `_MM_FROUND_TO_NEAREST_INT` with `_MM_FROUND_NO_EXC`, but this chunk does not inspect floating-point exception flags.

## Dependencies

Visible dependencies include:

- SIMD vector types and constructors from the same module or sibling x86 modules: `_mm_set_ph`, `_mm_setr_ph`, `_mm256_set_ph`, `_mm256_setr_ph`, `_mm512_set_ph`, `_mm512_setr_ph`, `_mm*_set1_ph`, `_mm*_set_epi*`, `_mm*_set_ps`, and `_mm*_set_pd`.
- AVX512-FP16 intrinsic wrappers defined earlier in `avx512fp16.rs`; this chunk only calls them.
- Assertion helpers for vector equality, likely defined elsewhere in the test support module: `assert_eq_m128h`, `assert_eq_m256h`, `assert_eq_m512h`, integer vector equality helpers, and float/double vector helpers.
- The `#[simd_test]` procedural/test attribute that enables target features and drives architecture-specific test execution.
- Immediate constants such as `_MM_FROUND_NO_EXC`, `_MM_FROUND_TO_NEAREST_INT`, `_MM_MANT_NORM_P75_1P5`, and `_MM_MANT_SIGN_NAN`.
- AVX512VL availability for many 128-bit and 256-bit packed operations, reflected by `enable = "avx512fp16,avx512vl"`.

## Risks and Edge Cases

- The range starts mid-test, so a per-file merge should include the missing `#[simd_test]` header and function signature for `test_mm256_maskz_rsqrt_ph` from the previous chunk.
- Most conversion tests use small exact positive values. They verify lane order, signedness, masking, and basic conversion, but not saturation, NaN, infinity, negative unsigned inputs, overflow, underflow, or inexact rounding behavior.
- Many rounded variants use `_MM_FROUND_NO_EXC` with values that do not distinguish all rounding modes. These tests catch call wiring but are not exhaustive semantic coverage for rounding controls.
- Alternating mask patterns are useful for merge/zero behavior, but they do not test all mask bits active, high-only masks, or masks wider than active lane counts with nonzero ignored bits.
- Scalar-half tests strongly depend on upper-lane preservation semantics. Any constructor lane-order misunderstanding would make expected vectors misleading.
- `const fn` tests check compile-time availability for selected helpers, but most runtime SIMD tests do not provide const-evaluation coverage.
- The tests assume `assert_eq_*` helpers compare half/floating values appropriately. Any tolerance, NaN handling, or bit-exact policy is outside this chunk.

## Unresolved Cross-Chunk References

- Public intrinsic definitions, target-feature attributes, `#[cfg_attr(test, assert_instr(...))]` codegen expectations, and any unsafe implementation details are earlier in `avx512fp16.rs`, outside this chunk.
- The beginning of `test_mm256_maskz_rsqrt_ph` is in the previous chunk; this chunk contains only lines 22172-22178 of that test.
- The test module opening, imports, type aliases, assertion helper definitions, and `simd_test` infrastructure are outside this line range.
- The implementation of `f16` literals and half-vector constructors is not visible here.
- The file ends at line 27501 with the test module closing brace, so there is no following chunk dependency for this file's test block.
