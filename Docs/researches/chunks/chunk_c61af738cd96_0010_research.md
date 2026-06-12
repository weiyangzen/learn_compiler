# Chunk Research: chunk_c61af738cd96_0010

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 45934-52877

## Scope

This chunk is inside the `avx512f.rs` SIMD test area for x86/x86_64 AVX-512F intrinsics. It does not define public intrinsic APIs; instead it validates already-defined APIs using `#[simd_test(enable = "...")]` test functions, mostly with fixed vectors, masks, immediate const generics, and architecture feature gates.

The range starts in the body of the preceding `_mm512_maskz_mul_ps` test and then covers tests for single-precision arithmetic, min/max, square root, fused multiply-add/subtract variants, approximate reciprocal operations, exponent/mantissa helpers, rounding-mode variants, conversions, gathers/scatters, comparison-mask operations, vector constructors, zero constructors, and the start of unaligned load/store tests. It ends inside `test_mm512_loadu_ps`; that test's assertion continues after the requested range.

## APIs Exercised

Visible intrinsic families include:

- Masked single-precision arithmetic: `_mm512_div_ps`, `_mm512_mask_div_ps`, `_mm512_maskz_div_ps`, and 256-bit/128-bit `avx512vl` variants for masked `mul`/`div`.
- Integer and float min/max: signed and unsigned `_mm512_{max,min}_epi32`, `_mm512_{max,min}_epu32`, `_mm512_{max,min}_ps`, plus masked/maskz 512/256/128 variants.
- Square root and reciprocal estimates: `_mm512_sqrt_ps`, `_mm*_mask{,z}_sqrt_ps`, `_mm*_rcp14_ps`, and `_mm*_rsqrt14_ps`.
- FMA variants: `_mm512_fmadd_ps`, `_mm512_fmsub_ps`, `_mm512_fmaddsub_ps`, `_mm512_fmsubadd_ps`, `_mm512_fnmadd_ps`, `_mm512_fnmsub_ps`, plus `mask`, `maskz`, and `mask3` forms and 256/128-bit `avx512vl` forms.
- Exponent/mantissa and scaling helpers: `_mm*_getexp_ps`, `_mm*_getmant_ps`, `_mm*_roundscale_ps`, `_mm*_scalef_ps`, `_mm*_fixupimm_ps`, and their masked forms.
- Ternary logic: `_mm512_ternarylogic_epi32`, `_mm256_ternarylogic_epi32`, `_mm_ternarylogic_epi32`, and masked/maskz forms using immediate truth tables.
- Rounding-control variants: 512-bit-only tests for `_mm512_*_round_ps`, including add/sub/mul/div/sqrt, FMA families, max/min, getexp, roundscale, scalef, fixupimm, getmant, and conversion variants using `_MM_FROUND_*` constants.
- Conversion APIs: float-to-int and int-to-float conversions, signed/unsigned widening and narrowing conversions, saturating signed/unsigned narrowing (`cvtsepi32`, `cvtusepi32`), truncating conversions (`cvtt*`), and half-precision pack/unpack conversion families (`cvtps_ph`, `cvtph_ps`, and round variants).
- Memory APIs: unsafe `_mm512_i32gather_ps`, `_mm512_mask_i32gather_ps`, `_mm512_i32gather_epi32`, `_mm512_mask_i32gather_epi32`, `_mm512_i32scatter_ps`, `_mm512_mask_i32scatter_ps`, `_mm512_i32scatter_epi32`, `_mm512_mask_i32scatter_epi32`, `_mm512_loadu_pd`, `_mm512_storeu_pd`, and the start of `_mm512_loadu_ps`.
- Comparison-mask APIs: ordered/unordered and predicate-based float comparisons for `ps`, scalar `ss`, scalar `sd`, plus signed and unsigned epi32/epu32 comparison masks and generic immediate comparison forms.
- Constructors and zero helpers: `_mm512_set_epi8`, `_mm512_set_epi16`, `_mm512_set_epi32`, `_mm512_setr_epi32`, `_mm512_set1_epi8`, `_mm512_set1_epi16`, `_mm512_set1_epi32`, `_mm512_set_ps`, `_mm512_setr_ps`, `_mm512_set1_ps`, `_mm512_set4_epi32`, `_mm512_set4_ps`, `_mm512_setr4_epi32`, `_mm512_setr4_ps`, `_mm512_setzero_si512`, `_mm512_setzero_epi32`, `_mm512_setzero_ps`, and `_mm512_setzero`.

Most APIs are exercised in three mask styles where applicable:

- plain operation, usually for 512-bit AVX-512F only;
- merge-masked form preserving a source vector in inactive lanes;
- zero-masked form zeroing inactive lanes;
- `mask3` FMA-style form, where inactive lanes come from the third arithmetic operand.

## Control Flow

Control flow is flat test code:

1. Each `#[simd_test]` function constructs one or more vector operands with `_mm*_set*` helpers.
2. It calls a target intrinsic, often first with a zero mask to validate merge/zero inactive-lane behavior, then with a full or partial mask to validate active-lane behavior.
3. It constructs expected vectors or scalar masks.
4. It asserts equality through helper assertions such as `assert_eq_m512`, `assert_eq_m512i`, `assert_eq_m512d`, `assert_eq_m256`, `assert_eq_m256i`, `assert_eq_m128`, `assert_eq_m128i`, or plain `assert_eq!`.

There are no loops except in scatter tests, where small `for` loops build expected arrays after the unsafe scatter writes. There are no public branches or dispatch paths in this chunk; test dispatch is handled by the `simd_test` harness and feature gating.

Unsafe blocks are limited to pointer-based gather/scatter/load/store intrinsics. They use local arrays and in-bounds index vectors with scale immediate `<4>` for word addressing.

## State

The chunk maintains only local test state:

- Vector values: local `a`, `b`, `c`, `src`, `r`, and `e` variables hold input, source, result, and expected SIMD values.
- Mask values: literal masks such as `0`, `0b00000000_11111111`, `0b11111111_00000000`, `0b10101010_10101010`, and `0b01111010_01111010` model lane activation and returned comparison masks.
- Immediate operands: const generic immediate arguments model rounding modes, mantissa controls, fixup controls, ternary-logic truth tables, comparison predicates, and gather/scatter scale factors.
- Memory state: gather tests read from local arrays created by `core::array::from_fn`; scatter tests mutate local arrays and compare them to constructed expected arrays.
- Floating-point edge state: tests intentionally include `f32::MAX`, `f32::MIN`, `f32::NAN`, infinities from overflow/divide-by-zero, tiny values sensitive to rounding, and half-precision payload constants encoded through integer vectors.

There is no persistent module-level state visible in this range.

## Dependencies

This chunk depends on definitions outside the requested line range:

- The surrounding `tests` module, imports, target gating, and helper assertion functions are defined earlier in `avx512f.rs` or shared test support.
- All tested intrinsics and constants are defined earlier in `avx512f.rs` or related x86 modules: vector types like `__m512`, `__m512i`, `__m512d`, constants such as `_MM_FROUND_NO_EXC`, `_MM_FROUND_CUR_DIRECTION`, `_CMP_LT_OQ`, `_CMP_GE_OS`, `_MM_CMPINT_LT`, `_MM_MANT_NORM_*`, and `_MM_MANT_SIGN_*`.
- `#[simd_test(enable = "avx512f")]` and `#[simd_test(enable = "avx512f,avx512vl")]` require the test harness to compile and run each function only with the requested CPU features.
- `black_box` is used in the unaligned load tests to keep pointer loads from being optimized away.
- The chunk assumes Rust's const-eval support for many `const fn` tests and const generic immediates; non-const tests are used where floating-point behavior or unsafe memory operations are involved.

## Risks

- The range starts mid-test and ends mid-test, so local review cannot fully validate the first `_mm512_maskz_mul_ps` test or the final `_mm512_loadu_ps` test without adjacent chunks.
- A visible likely test bug appears in `test_mm_maskz_max_ps`: after validating `_mm_maskz_max_ps(0, ...)`, the nonzero-mask path calls `_mm_mask_max_ps(...)` rather than `_mm_maskz_max_ps(...)`. That means the active-lane behavior is covered, but the nonzero zero-masked API path is not directly exercised there.
- Many expected values encode lane order through `_mm*_set_ps` versus `_mm*_setr_ps`. These helpers intentionally reverse or preserve order, so an incorrect choice can make a test pass or fail for lane-order reasons rather than intrinsic semantics.
- Several unsigned conversion tests compare results through signed `i32`/`i8` representations, using values like `-1` for all-ones unsigned outputs. This is normal for SIMD integer bit patterns but can obscure whether a result is a saturating value, an invalid-conversion all-ones value, or a signed value.
- Rounding tests assert exact `f32` bit-level results for tiny values and mode-dependent arithmetic. They are valuable for regressions but sensitive to backend lowering, immediate handling, and exception-suppression controls.
- Half-precision tests use large integer literals such as `4323521613979991040` as packed half payloads. These are compact but opaque; a wrong payload would be hard to audit without decoding the half lanes.
- Some binary mask literals have unusual grouping or leading zeros, for example `0b000001010_00001010` and `0b01100000_0110000`. They may be numerically intentional, but their formatting is easy to misread during maintenance.
- Unsafe gather/scatter/load/store tests rely on valid local pointers and in-bounds scaled indexes. The current indexes are bounded by 256-element arrays, but future edits to scale or index vectors could introduce undefined behavior in tests.

## Unresolved Cross-Chunk References

- Lines before 45934 contain the start of `test_mm512_maskz_mul_ps` and likely the preceding multiplication test family; this chunk only sees its tail.
- Earlier parts of `avx512f.rs` define the public intrinsics being tested, including the macro or intrinsic lowering patterns that this chunk validates.
- Earlier test-support code defines `simd_test`, `assert_eq_m*` helpers, `black_box`, and any architecture-specific test setup.
- Lines after 52877 complete `test_mm512_loadu_ps` and continue the memory-load/store test sequence. The final assertion for `_mm512_loadu_ps` is outside this chunk.
- Adjacent chunks are needed to determine whether the comparison-mask and constructor test families continue into double-precision or integer-width variants beyond the visible line range.
