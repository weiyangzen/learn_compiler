# Chunk Research: chunk_853f8bf683dc_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/ld_st_tests_aarch64.rs`
Line range: 1-6960

## Scope

This chunk is the opening portion of a generated Rust test source for AArch64 SVE load/store intrinsics in `core_arch`. The file header says it is generated from `crates/stdarch-gen-arm/spec/sve` and should be regenerated with `cargo run --bin=stdarch-gen-arm -- crates/stdarch-gen-arm/spec` rather than edited manually.

The chunk contains imports, shared test data, vector comparison helpers, and most of the generated load/store round-trip tests through the `svld4_vnum_*` family. It covers 295 `unsafe fn test_*` bodies visible up to line 6960: 285 plain `#[simd_test(enable = "sve")]` tests and 10 `#[simd_test(enable = "sve,f64mm")]` read-only load tests. The requested range ends inside the final assertion of `test_svld4_vnum_u64_with_svst4_vnum_u64`; the function closes immediately after the range.

## APIs And Test Surface

- Imports:
  - `use super::*` brings the SVE intrinsic types and functions under test into scope.
  - `Box`, `TryFrom`, `TryInto`, `LazyLock`, and `Vec` support generated fixtures and conversions. `Box` is imported in this chunk but not visibly used before line 6960.
  - `stdarch_test::simd_test` supplies the target-feature-aware test attribute.
- Static fixtures:
  - `F32_DATA`, `F64_DATA`, `I8_DATA`, `I16_DATA`, `I32_DATA`, `I64_DATA`, `U8_DATA`, `U16_DATA`, `U32_DATA`, and `U64_DATA` are `LazyLock` arrays sized at five times a conservative maximum lane count for each element width.
  - Integer and float fixtures are sequential lane values; `I8_DATA` wraps through the signed byte range with `((i + 128) % 256 - 128) as i8`.
- Assertion helpers:
  - `assert_vector_matches_f32`, `assert_vector_matches_f64`, `assert_vector_matches_i8`, `assert_vector_matches_i16`, `assert_vector_matches_i32`, `assert_vector_matches_i64`, `assert_vector_matches_u8`, `assert_vector_matches_u16`, `assert_vector_matches_u32`, and `assert_vector_matches_u64`.
  - Each helper is `#[target_feature(enable = "sve")]`, reads the first-fault register with `svrdffr`, checks at least the first active lane with `svptest_first`, compares only defined lanes with `svcmpne_*`, and fails if `svptest_any` finds a mismatch.
- Main tested intrinsic families in this chunk:
  - Contiguous `svld1_*` paired with `svst1_*`.
  - Gather/scatter `svld1_gather_*` and `svst1_scatter_*` forms using signed/unsigned 32-bit and 64-bit indices, byte offsets, vector bases, scalar index offsets, and scalar byte offsets.
  - Vector-number forms `svld1_vnum_*` and `svst1_vnum_*`.
  - `svld1ro_*` read-only replicated loads requiring `sve,f64mm`.
  - `svld1rq_*` replicated quadword loads.
  - Sign-extending loads `svld1sb_*`, `svld1sh_*`, `svld1sw_*` paired with byte/halfword/word stores.
  - Zero-extending loads `svld1ub_*`, `svld1uh_*`, `svld1uw_*` paired with byte/halfword/word stores.
  - Structure loads/stores `svld2_*`/`svst2_*`, `svld3_*`/`svst3_*`, and `svld4_*`/`svst4_*`, including `*_vnum_*` variants and tuple lane extraction with `svget2_*`, `svget3_*`, and `svget4_*`.

## Control Flow

The tests are generated as direct-line procedural checks rather than table-driven loops. The dominant pattern is:

1. Allocate a stack `storage` array large enough for common SVE vector lengths.
2. Build expected lane data with `svindex_*`, or for floating-point vectors convert signed integer indices with `svcvt_f32_s32_x` or `svcvt_f64_s64_x`.
3. Store the vector with the matching `svst*` or `svst*_scatter*` intrinsic.
4. Iterate over the whole storage array and assert every touched element either remains zero or equals its logical element index. This permits untouched trailing elements and also permits lane zero to remain zero.
5. Call `svsetffr()` before the load under test.
6. Load through the corresponding `svld*` intrinsic.
7. Compare the loaded vector or tuple lanes through the type-specific `assert_vector_matches_*` helper.

Gather/scatter tests vary this basic flow by constructing address vectors. Some use element indices such as `svindex_s32(0, 1)` or `svindex_u64(0, 1)`, some use byte offsets with element-size strides, and some build vector bases by casting `storage.as_ptr()` to integer addresses and adding vector offsets. The `u32base_*` forms use 32-bit base vectors plus a scalar base expression derived from `storage.as_ptr()`; the `u64base_*` forms use absolute 64-bit pointer values in the vector base.

The `*_vnum_*` tests calculate `len` with `svcntb`, `svcnth`, `svcntw`, or `svcntd`, store at vector number `1`, and expect lane values starting at `len` for single-vector tests or `len + tuple_index` with tuple stride `2`, `3`, or `4`.

The `svld1ro_*` tests are guarded by `if svcntb() < 32 { println!(...); return; }`, because the expected read-only load behavior assumes at least 32 bytes of SVE vector length. All other visible tests rely on the `simd_test` target feature gating rather than runtime skipping.

## State And Data Effects

- The only persistent state defined in this chunk is the set of `LazyLock` static data arrays. They initialize on first use and are immutable afterward.
- Each test mutates only local stack `storage` arrays and SVE architectural state touched by the tested intrinsics.
- The first-fault register is relevant test state. Tests call `svsetffr()` before loads, and assertion helpers read `svrdffr()` to restrict comparisons to lanes considered defined by the load.
- Tests using `svst*` write through raw pointers derived from local arrays. They assume the generated array sizes are sufficient for the current SVE vector length and tuple width.
- Gather/scatter tests intentionally exercise pointer arithmetic as integer data, including casts from Rust pointers to `u64` or `i64`; the result is passed to architecture intrinsics rather than dereferenced directly by Rust.
- The tests do not return values and have no public runtime API beyond their registration through the `simd_test` harness.

## Dependencies

- These tests depend on AArch64 SVE intrinsic declarations and SVE vector/predicate types from the surrounding `super::*` module in `core_arch`.
- The `stdarch_test::simd_test` macro is required to compile and run each test under the requested target feature set.
- The generated code depends heavily on Rust conversion traits:
  - `try_into().unwrap()` and `TryFrom`/`TryInto` appear in lane-index constants, scalar offsets, and fixture array construction.
  - Fixture initialization depends on `Vec::collect()` followed by conversion into fixed-size arrays.
- Runtime execution depends on SVE-capable hardware or an SVE-capable test environment. The `svld1ro_*` subset additionally requires the `f64mm` feature and at least a 32-byte SVE vector length.
- Correctness depends on SVE first-fault semantics, predicate constructors such as `svptrue_b8/b16/b32/b64`, comparison predicates `svcmpne_*`, predicate tests `svptest_first` and `svptest_any`, lane-count intrinsics `svcnt*`, and tuple create/get intrinsics.

## Risks And Invariants

- The source is generated. Manual edits to this file can be overwritten and can desynchronize tests from the SVE spec input.
- Most test bodies are unsafe because they call architecture intrinsics and pass raw pointers. Any mismatch between storage sizing, element size, vector length, tuple arity, or offset scale can become out-of-bounds memory access in the intrinsic.
- The storage arrays use fixed sizes such as 1280 bytes for `i8/u8`, 640 halfwords, 320 words/floats, and 160 doublewords/doubles. This encodes an assumed maximum tested SVE vector length; if the harness runs with a larger vector length than anticipated, contiguous, gather/scatter, or tuple stores could overflow.
- The whole comparison strategy depends on first-fault register handling. A load that changes FFR unexpectedly, or a test that forgets `svsetffr()`, could either mask lanes or fail through `svptest_first`.
- The storage scan assertion is intentionally loose: `val == 0 || val == i`. It confirms generated stores landed on plausible element positions, but it cannot distinguish an intentionally stored zero from an untouched zero and may not detect every missing lane write.
- Pointer-to-integer base construction is architecture- and address-model-sensitive. The `u32base_*` forms derive scalar bases from `storage.as_ptr()` and 32-bit vector bases, so truncation or unusual address layouts would be a risk if not matched to the intrinsic ABI.
- `svld1ro_*` tests only run their assertions when `svcntb() >= 32`; platforms below that width report a skip with `println!` and return successfully.
- Tuple tests rely on constant generic lane extraction indices like `svget4_u64::<{ 3usize as i32 }>` matching the tuple arity. Generator mistakes in tuple index or expected stride would compile for valid indices but test the wrong tuple lane.
- The requested chunk boundary cuts off the closing `);` and `}` of `test_svld4_vnum_u64_with_svst4_vnum_u64`, so line-range-only analysis sees an incomplete final function even though the source file continues cleanly.

## Unresolved Cross-Chunk References

- Lines after 6960 contain the tail of `test_svld4_vnum_u64_with_svst4_vnum_u64` and then begin the `svldff1_*` first-fault load tests. Those are outside this requested chunk.
- Later chunks likely use the same static fixtures and assertion helpers defined here, so merged per-file analysis should treat these opening definitions as shared infrastructure for the entire generated test file.
- The actual intrinsic implementations, type aliases, and predicate semantics are outside this file in the surrounding AArch64 SVE `core_arch` modules and LLVM/codegen lowering.
- The `simd_test` macro expansion and target-feature dispatch behavior are outside this chunk.
- The generator input under `crates/stdarch-gen-arm/spec/sve` is not visible in this chunk, so the source of the family ordering, storage sizes, and skip policy cannot be verified here.
