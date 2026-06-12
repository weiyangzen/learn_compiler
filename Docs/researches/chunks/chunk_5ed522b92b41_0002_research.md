# Chunk Research: chunk_5ed522b92b41_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/ld_st_tests_aarch64.rs`
Line range: 6961-11235

## Scope

This chunk is the final generated SVE load/store test slice for AArch64 stdarch. It begins with the last two closing lines of the preceding `test_svld4_vnum_u64_with_svst4_vnum_u64` function, then defines only `#[simd_test(enable = "sve")] unsafe fn` tests through the file end.

The covered tests validate first-faulting loads (`svldff1*`), non-faulting loads (`svldnf1*`), non-temporal load/store pairs (`svldnt1*` with `svstnt1*`), prefetch intrinsics (`svprf*`), and direct FFR manipulation (`svsetffr`, `svrdffr`, `svrdffr_z`, `svwrffr`). The file is generated from stdarch SVE specs, so edits should be made in the generator/spec inputs rather than this Rust output.

## APIs And Test Surfaces

Visible test functions are all private test entry points expanded by `stdarch_test::simd_test`:

- Lines 6964-7748 test first-faulting `svldff1_{f32,f64,s*,u*}` forms, including contiguous, gather-by-index, gather-by-byte-offset, gather-by-address-base, base-plus-index, base-plus-offset, and vector-number (`vnum`) addressing.
- Lines 7750-9679 test widening first-faulting forms: signed `svldff1sb`, `svldff1sh`, `svldff1sw` and unsigned `svldff1ub`, `svldff1uh`, `svldff1uw`, across scalar, gather, base, base-plus-index/offset, and `vnum` forms where the architecture exposes them.
- Lines 9682-10508 test non-faulting loads: `svldnf1_*`, signed widening `svldnf1{s b,sh,sw}_*`, unsigned widening `svldnf1{ub,uh,uw}_*`, and their `vnum` variants.
- Lines 10510-10802 start non-temporal load/store pair tests for `f32`, `f64`, signed integers, unsigned integers, and `vnum` addressing; lines 10816-10902 complete the visible unsigned `vnum` cases. These pair `svstnt1*` stores with `svldnt1*` loads and assert the stored lane pattern.
- Lines 10904-11221 test prefetch intrinsics: basic `svprfb/h/w/d`, gather `s32/u32/s64/u64` offset/index forms, `u64base`, `u32base_{offset,index}`, `u64base_{offset,index}`, and `vnum`.
- Lines 11224-11235 test FFR state directly through `test_ffr`.

The tests exercise many core SVE intrinsic APIs imported from `super::*`: predicate constructors (`svptrue_b*`), vector index constructors (`svindex_*`), vector length queries (`svcntb`, `svcnth`, `svcntw`, `svcntd`), conversions (`svcvt_f32_s32_x`, `svcvt_f64_s64_x`), duplication (`svdup_n_u64`, `svdup_n_u8_z`, `svdupq_n_b8`), addition (`svadd_u64_x`), load/store/prefetch intrinsics, and FFR APIs.

## Control Flow

Each test is a straight-line `unsafe` function with no branches except local validation loops in the non-temporal store/load tests:

- First-faulting and non-faulting load tests generally call `svsetffr()`, execute a related ordinary load such as `svld1_*` or widening `svld1*` to warm/probe the same address form, execute the tested `svldff1*` or `svldnf1*` intrinsic, then compare against an expected SVE vector.
- Gather tests synthesize lane-wise indices or byte offsets using `svindex_*`. Index forms use element indexes such as `0, 1`; offset forms use byte strides matching element width, for example `4` for `f32/i32/u32` and `8` for `f64/i64/u64`.
- `u64base` tests create a vector of absolute addresses by duplicating a static data pointer, adding lane byte offsets with `svadd_u64_x`, and passing that address vector to the gather intrinsic.
- `u32base_index` tests use `svindex_u32` as the base vector and pass an immediate-like scalar derived from `DATA.as_ptr() as i64 / element_size + 1`, expecting values beginning at element 1.
- `u32base_offset` tests use `svindex_u32` byte bases and a scalar byte offset `DATA.as_ptr() as i64 + element_size`, also expecting values beginning at element 1.
- `vnum` tests use vector-number addressing with `vnum = 1`; expected vectors start at the current SVE lane count for the element width.
- Non-temporal tests allocate fixed-size stack arrays, store an index vector with `svstnt1*`, scan the entire storage to allow either untouched zeroes or the written index value, reset FFR, load with `svldnt1*`, and assert the loaded vector.
- Prefetch tests only call the prefetch intrinsic after constructing the address mode. They bind the result to `loaded`, but there is no value assertion because prefetch intrinsics have no architectural data result to compare.
- `test_ffr` sets FFR, reads it, checks that all lanes materialize as `1` under the active predicate, writes an alternating predicate with `svwrffr`, reads it back with `svrdffr_z`, and compares the materialized bytes against the written predicate.

There is no inter-test call graph. Shared behavior comes from common helpers defined before this chunk.

## State And Data

The tests depend on immutable static `LazyLock` data arrays defined near the top of the file: `F32_DATA`, `F64_DATA`, `I8_DATA`, `I16_DATA`, `I32_DATA`, `I64_DATA`, `U8_DATA`, `U16_DATA`, and `U64_DATA`. Those arrays contain ascending lane-sized values, except `I8_DATA` wraps through the signed `i8` range. Expected vectors are therefore generated with `svindex_*` or by converting integer index vectors to float.

The only mutable local state is stack storage in non-temporal tests. Array sizes mirror earlier file conventions and are intentionally much larger than a minimum SVE vector length: 1280 bytes/elements for 8-bit lanes, 640 for 16-bit, 320 for 32-bit, and 160 for 64-bit. This gives enough room for vector-length-scalable operations across supported SVE widths and for `vnum = 1` accesses.

The main architectural state touched by this chunk is FFR. Most tests call `svsetffr()` before the tested load or prefetch. The assertion helpers outside the chunk read FFR via `svrdffr()` and use it as the predicate mask for comparing only lanes considered defined. `test_ffr` is the only function here that intentionally writes a non-all-true FFR with `svwrffr`.

## Dependencies

Important in-file dependencies from earlier chunks:

- `use super::*` brings all target SVE intrinsic wrappers, SVE vector/predicate types, and `svprfop` into scope.
- `stdarch_test::simd_test` supplies the runtime feature-gated test harness for SVE.
- `TryInto` conversions are used heavily to build scalar operands with exact integer types expected by generated intrinsic signatures.
- `assert_vector_matches_{f32,f64,i8,i16,i32,i64,u8,u16,u32,u64}` compare vectors under the current FFR-defined predicate and depend on `svcmpne_*`, `svptest_first`, and `svptest_any`.
- The static data arrays supply valid pointers for contiguous and gather loads and prefetches.

External dependencies are the Rust stdarch AArch64 SVE intrinsic implementations and an AArch64 target/test environment with SVE enabled. These tests will only execute meaningfully under an SVE-capable runner or emulator that supports the `#[simd_test(enable = "sve")]` harness.

## Risks And Edge Cases

- The chunk starts at line 6961 inside the tail of the prior `svld4` test. A chunk-only reader should not treat lines 6961-6962 as an independent item.
- These are generated tests with substantial repetition. A single spec/generator mistake would be replicated across many nearly identical test bodies, so broad visual similarity is not proof that each intrinsic signature or predicate width is correct.
- First-faulting and non-faulting tests use valid in-bounds data only. They validate normal successful loads and FFR-preserved defined lanes, but they do not exercise actual page faults, inaccessible lanes, partial faults, or out-of-bounds suppressed lanes.
- Assertion correctness depends on FFR being all true or meaningfully set before comparison. Because `assert_vector_matches_*` reads FFR, missing or misplaced `svsetffr()` would change which lanes are checked. The generated pattern usually resets FFR immediately before the tested operation.
- Prefetch tests are compile/smoke tests only. They do not assert memory side effects, cache behavior, or returned values; the local `loaded` binding is intentionally unused under `#![allow(unused)]`.
- Pointer-to-integer address construction appears throughout gather-base tests. It is acceptable for these intrinsic smoke tests but is inherently target/address-width-sensitive and only makes sense for the intended AArch64 test configuration.
- Non-temporal store validation allows each storage element to remain zero or equal its index. This accommodates inactive lanes and untouched storage, but for index `0` the assertion cannot distinguish an untouched zero from a correctly written zero.
- The fixed local storage sizes assume maximum vector lengths covered by the test environment and generator convention. If future SVE/SVE-like vector lengths exceed those assumptions, `vnum = 1` tests could become too small.

## Unresolved Cross-Chunk References

- The top of the file is needed for imports, data-array definitions, assertion helpers, and the generated-file warning/regeneration command.
- The previous chunk contains the opening and most of the `test_svld4_vnum_u64_with_svst4_vnum_u64` function whose closing lines appear at 6961-6962.
- The intrinsic definitions being tested live outside this test file under the `core_arch::aarch64::sve` module exposed by `super::*`.
- The `simd_test` macro expansion and target-feature test runner behavior are outside this source path.
- The stdarch generator inputs under `crates/stdarch-gen-arm/spec/sve` are the authoritative source for why this exact set of tests and address modes is emitted.
