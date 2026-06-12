# Chunk Research: chunk_a5b7b9f191c8_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/loongarch64/lsx/tests.rs`
Line range: 8960-9562

## Scope

This chunk is part of an automatically generated LoongArch LSX intrinsic test file. The visible range begins inside the tail of a previous `assert_eq!` block at lines 8960-8964, then defines standalone `#[simd_test(enable = "lsx")]` unsafe test functions for floating-point compare intrinsics and immediate vector replication intrinsics through line 9562.

## APIs Covered

The chunk exercises these LSX APIs from `core_arch::loongarch64::*`:

- Floating compare, compare-less-than: `lsx_vfcmp_clt_d`, `lsx_vfcmp_clt_s`.
- Floating compare, compare-not-equal: `lsx_vfcmp_cne_d`, `lsx_vfcmp_cne_s`.
- Floating compare, compare-ordered: `lsx_vfcmp_cor_d`, `lsx_vfcmp_cor_s`.
- Floating compare, compare-unordered/equal and unordered/relational forms: `lsx_vfcmp_cueq_d`, `lsx_vfcmp_cueq_s`, `lsx_vfcmp_cule_d`, `lsx_vfcmp_cule_s`, `lsx_vfcmp_cult_d`, `lsx_vfcmp_cult_s`, `lsx_vfcmp_cun_d`, `lsx_vfcmp_cun_s`, `lsx_vfcmp_cune_d`, `lsx_vfcmp_cune_s`.
- Floating compare, signaling/quiet predicate variants: `lsx_vfcmp_saf_d`, `lsx_vfcmp_saf_s`, `lsx_vfcmp_seq_d`, `lsx_vfcmp_seq_s`, `lsx_vfcmp_sle_d`, `lsx_vfcmp_sle_s`, `lsx_vfcmp_slt_d`, `lsx_vfcmp_slt_s`, `lsx_vfcmp_sne_d`, `lsx_vfcmp_sne_s`, `lsx_vfcmp_sor_d`, `lsx_vfcmp_sor_s`, `lsx_vfcmp_sueq_d`, `lsx_vfcmp_sueq_s`, `lsx_vfcmp_sule_d`, `lsx_vfcmp_sule_s`, `lsx_vfcmp_sult_d`, `lsx_vfcmp_sult_s`, `lsx_vfcmp_sun_d`, `lsx_vfcmp_sun_s`, `lsx_vfcmp_sune_d`, `lsx_vfcmp_sune_s`.
- Immediate vector replication: `lsx_vrepli_b::<-452>`, `lsx_vrepli_d::<-330>`, `lsx_vrepli_h::<139>`, `lsx_vrepli_w::<-110>`.

The test functions themselves are private Rust test entry points named `test_lsx_*`. They are exposed to the test harness through `#[simd_test(enable = "lsx")]`, which gates execution on LSX availability.

## Control Flow

Each visible complete test follows the same straight-line pattern:

1. Construct one or two input vectors using `u64x2::new` for `_d` double-width compare tests or `u32x4::new` for `_s` single-width compare tests.
2. Construct the expected result with `i64x2::new`.
3. Call the target LSX intrinsic inside `assert_eq!`.
4. Convert integer bit-pattern vectors to the intrinsic argument/result vector types with `transmute`.
5. Wrap input operands in `black_box` so the compiler cannot trivially fold the intrinsic call away during testing.

The `vrepli_*` tests are even smaller: they construct only the expected `i64x2` result and assert that a const-generic immediate intrinsic produces the same 128-bit vector after `transmute`.

There are no branches, loops, helper calls defined in this chunk, or data-dependent control-flow decisions. Failure control flow is entirely `assert_eq!` panic behavior from the Rust test harness.

## State And Data

All state is local to each test function. The tests do not mutate globals or share values across functions.

The `_d` compare tests use two 64-bit integer lanes as raw IEEE-754 double bit patterns and expect a two-lane `i64x2` mask. The `_s` compare tests use four 32-bit integer lanes as raw IEEE-754 single bit patterns but still compare against an `i64x2`; each 64-bit expected element packs two 32-bit lane masks. Values such as `-1`, `0`, `4294967295`, and `-4294967296` encode all-ones/all-zero 32-bit lane masks in low or high halves of each 64-bit result lane.

The `vrepli_*` tests validate sign-extended or element-width-repeated immediates by checking the fully packed 128-bit result as two `i64` lanes. For example, the byte, halfword, word, and doubleword replication tests each choose one const immediate and compare the resulting replicated vector layout.

## Dependencies

Visible dependencies are inherited from the file prelude:

- `crate::core_arch::loongarch64::*` provides the LSX intrinsic functions.
- `crate::core_arch::simd::*` provides vector constructors such as `u64x2::new`, `u32x4::new`, and `i64x2::new`.
- `crate::mem::transmute` is used for bit-level vector reinterpretation.
- `std::hint::black_box` inhibits compile-time elision/folding of test operands.
- `stdarch_test::simd_test` supplies the LSX-enabled test attribute.

The chunk also depends on Rust's `assert_eq!` macro and on the target/runtime supporting LoongArch LSX for these tests to execute.

## Risks

- The tests rely heavily on `unsafe` `transmute`; correctness assumes the vector wrapper types have the expected 128-bit layouts and lane packing on LoongArch.
- The `_s` expected values are less readable because four 32-bit comparison masks are packed into two `i64` values; sign and half-lane packing mistakes can look like unusual decimal constants.
- Each intrinsic is tested with a single generated input pair, so coverage is smoke-test style rather than exhaustive. NaN, signed-zero, infinity, and exception-flag edge behavior is not visibly covered in this chunk, even though several predicate names distinguish ordered/unordered and signaling/quiet semantics.
- The immediate replication tests cover only one immediate per element size. They validate encoding and sign/replication behavior for those constants but not full immediate boundary coverage.
- The file is generated, so manual edits to the source test file would likely be overwritten by the generator referenced at the file top.

## Unresolved Cross-Chunk References

- Lines 8960-8964 are the closing portion of a test that began before this chunk. The intrinsic name, inputs, and expected result for that preceding test are outside the requested range.
- The import prelude and generator comment are outside this chunk; dependency names are inferred from the file-level context visible at the top of `tests.rs`.
- The actual intrinsic implementations, macro expansion of `#[simd_test]`, vector type definitions, and generator logic are outside this file chunk.
- The next chunk likely continues with additional LSX generated tests after `test_lsx_vrepli_w`; no downstream grouping or final per-file synthesis is performed here.
