# Chunk Research: chunk_b015b04e737f_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/loongarch64/lasx/tests.rs`
Line range: 10398-17654

## Scope

This chunk is a large middle/tail slice of the generated LoongArch64 LASX intrinsic test file. It starts inside the already-open `test_lasx_xvffint_s_l` function and then contains 314 complete `#[simd_test(enable = "lasx")] unsafe fn` tests through the final visible `test_lasx_insert_128_hi` helper test.

The code is executable Rust test code, but every test is straight-line. Each complete test builds fixed SIMD vector inputs, computes or stores an expected result, invokes one LASX intrinsic from `core_arch::loongarch64`, transmutes the intrinsic result into a comparable vector or scalar type, and asserts equality. The visible test families cover floating-point conversion and rounding, memory load/store intrinsics, element insertion/extraction, permutation, widening arithmetic, multiply-add widening arithmetic, rotate and narrow/round/saturating narrow operations, branch-condition helpers, floating-point comparison predicates, vector immediate replication, and 128-bit lane cast/concat/extract/insert helpers.

## APIs And Test Surface

- The public test API is a set of private `unsafe fn test_lasx_*` functions annotated with `#[simd_test(enable = "lasx")]`; the test harness discovers and runs them only when LASX is enabled.
- The first visible lines are the end of `test_lasx_xvffint_s_l`, which began before this chunk. Its assertion calls `lasx_xvffint_s_l` with two vector operands and compares against an `i64x4` bit-pattern result.
- Floating-point conversion and rounding tests include `lasx_xvftintrz_w_d`, `xvftintrp_w_d`, `xvftintrm_w_d`, `xvftintrne_w_d`, high/low single-to-long conversions such as `xvftinth_l_s` and `xvftintl_l_s`, integer-to-float high/low variants such as `xvffinth_d_w` and `xvffintl_d_w`, and floating round-to-integral variants `xvfrintrne_*`, `xvfrintrz_*`, `xvfrintrp_*`, and `xvfrintrm_*`.
- Memory tests include vector load/store `lasx_xvld::<0>` and `lasx_xvst::<0>`, lane store intrinsics `lasx_xvstelm_b::<0, 9>`, `xvstelm_h::<0, 6>`, `xvstelm_w::<0, 3>`, `xvstelm_d::<0, 0>`, indexed load/store `xvldx`/`xvstx`, and replicated loads `xvldrepl_b/h/w/d::<0>`.
- Element movement tests include `xvinsve0_w/d`, `xvpickve_w/d`, `xvinsgr2vr_w/d`, `xvpickve2gr_w/wu/d/du`, `xvreplve0_b/h/w/d/q`, `xvpickve_d_f`, and `xvpickve_w_f`.
- Permutation and immediate construction tests include `xvldi::<2680>`, `xvpermi_q::<49>`, `xvpermi_d::<137>`, `xvperm_w`, and vector replicate-immediate tests `xvrepli_b::<498>`, `xvrepli_d::<169>`, `xvrepli_h::<-387>`, and `xvrepli_w::<-388>`.
- Extension tests cover both LASX-specific and LSX-to-LASX widening helpers: `xvextl_qu_du`, `vext2xv_*`, `xvexth_*`, and `xvextl_q_d`.
- Widening arithmetic dominates the middle of the chunk. It covers even/odd add, subtract, multiply, and multiply-add families across signed, unsigned, and mixed signedness forms, such as `xvaddwev_*`, `xvsubwev_*`, `xvmulwev_*`, `xvaddwod_*`, `xvsubwod_*`, `xvmulwod_*`, `xvhaddw_*`, `xvhsubw_*`, `xvmaddwev_*`, and `xvmaddwod_*`.
- Shift/round/narrow tests include `xvssrlrn_*`, `xvssrln_*`, immediate right-shift narrow families `xvsrlni_*`, `xvsrlrni_*`, `xvssrlni_*`, `xvssrlrni_*`, `xvsrani_*`, `xvsrarni_*`, `xvssrani_*`, and `xvssrarni_*`.
- Floating-point comparison tests cover many ordered/unordered and signaling/quiet predicate intrinsics: `xvfcmp_caf_*`, `ceq`, `cle`, `clt`, `cne`, `cor`, `cueq`, `cule`, `cult`, `cun`, `cune`, plus the matching `saf`, `seq`, `sle`, `slt`, `sne`, `sor`, `sueq`, `sule`, `sult`, `sun`, and `sune` variants for `s` and `d` widths.
- The tail tests cover 128-bit lane helper intrinsics: `lasx_cast_128_s`, `lasx_cast_128_d`, `lasx_cast_128`, `lasx_concat_128_s/d`, `lasx_concat_128`, `lasx_extract_128_lo/hi_s`, `extract_128_lo/hi_d`, generic `extract_128_lo/hi`, and corresponding low/high insert helpers.

## Control Flow

Control flow is intentionally simple and repetitive. Each complete test runs independently under the SIMD test harness:

1. Construct one or more input vectors or byte arrays with fixed literals.
2. Construct an expected result as `i64x4`, `i64x2`, a scalar integer, or a byte-array bit pattern.
3. Pass intrinsic operands through `black_box` to discourage constant folding and through `transmute` to match the intrinsic ABI type.
4. Invoke exactly one LASX intrinsic under test.
5. Convert the return value, or mutated output buffer, back to a comparable representation and call `assert_eq!`.

There are no loops, branches, helper calls defined in this chunk, or data-dependent control-flow decisions inside the tests. Branch-condition intrinsics such as `xbnz_*` and `xbz_*` are tested as pure scalar-return operations; they do not branch in Rust code.

The only tests with observable local state changes are store-style tests. `xvst`, `xvstelm_*`, and `xvstx` mutate local stack arrays through raw pointers and then compare the final memory image. All other complete tests are value-return assertions.

## State And Data Effects

- Most tests have only stack-local immutable vector inputs and expected vectors.
- Store tests allocate mutable stack arrays, pass `as_mut_ptr()` into LASX store intrinsics, and assert on the post-store byte layout after `transmute(o)`.
- Load tests pass stack-array `as_ptr()` values to LASX load intrinsics; these are unsafe raw-pointer reads but use local arrays with enough visible storage for the tested zero offsets.
- Scalar extraction tests intentionally compare against `i32`, `u32`, `i64`, or `u64`, verifying sign extension or zero extension at the scalar boundary.
- The 128-bit cast tests compare only `as_array()[0..2]`, which means the low 128 bits are the asserted contract while the high lanes are intentionally ignored or unspecified for those casts.
- Floating-point inputs are encoded as `u32x8` or `u64x4` bit patterns and compared as integer mask/result bit patterns. This avoids Rust floating equality complications and validates exact architectural output bits.

## Dependencies

- File-level imports outside this chunk provide the required APIs: `crate::core_arch::{loongarch64::*, simd::*}`, `crate::mem::transmute`, `std::hint::black_box`, and `stdarch_test::simd_test`.
- The tested intrinsic functions are defined in the LoongArch64 LASX core-arch module, not in this test file.
- Vector constructors such as `i8x32::new`, `u32x8::new`, `i64x4::new`, and `u64x2::new` come from the local SIMD type support imported via `simd::*`.
- The test harness depends on `#[simd_test(enable = "lasx")]` to compile or execute each test with the LASX target feature enabled.
- Unsafe correctness depends on `transmute` layout compatibility between Rust SIMD test vectors, intrinsic ABI vector types, scalar result types, and byte arrays.
- Pointer tests depend on stack array alignment and valid offsets accepted by the intrinsic wrappers; this chunk uses constant offsets, mostly `0`, and visible arrays large enough for the tested accesses.

## Risks And Invariants

- This file is generated. Manual edits to literals, lane order, immediate constants, or expected bit patterns risk invalidating the architecture conformance test without changing the surrounding structure.
- The chunk begins mid-function. A chunk-local parser will see trailing code for `test_lasx_xvffint_s_l` before its signature and input setup, so reports or validators must account for the previous chunk.
- Nearly every assertion relies on `transmute`; type width and lane-count mismatches would be undefined or fail to compile. The invariant is that each source and destination type has exactly the expected 256-bit, 128-bit, or scalar width.
- Immediate generic parameters must remain within each intrinsic's architectural range. Examples include lane indices, store-element selectors, permute controls, shift amounts, and replicated immediates.
- Store tests are more fragile than pure value tests because they verify byte-level memory layout after raw-pointer mutation. Endianness, lane order, and intrinsic offset semantics are all part of the expected result.
- Floating-point comparison masks are represented as signed `i64x4` values such as `-1`, `0`, `4294967295`, or `-4294967296`; these encode lane-width masks packed into 64-bit words and should not be simplified as ordinary boolean values.
- Some tests intentionally use unsigned source vectors with signed expected `i64x4` bit patterns. The sign of the expected container is not semantic; it is a compact representation of the raw 256-bit result.
- `black_box` is part of the test contract. Removing it can allow compile-time folding and reduce coverage of intrinsic lowering/code generation.
- The cast-128 tests assert only the first two 64-bit lanes. Treating the whole `i64x4` expected vector as required state would overstate the visible contract.

## Unresolved Cross-Chunk References

- The start of `test_lasx_xvffint_s_l` is outside this chunk, so its local input declarations and function attribute must be read from the previous chunk to reconstruct the complete test.
- Earlier LASX tests in this same file cover many intrinsic families that are not visible here, including the start of the floating conversion sequence. This chunk should be merged with neighboring reports for a full per-file inventory.
- The intrinsic implementations and target-feature gating live in the LoongArch64 LASX module outside this test file; this chunk verifies behavior but does not explain how each intrinsic lowers to LLVM or machine instructions.
- The generated source database or script that produced these literal vectors is not visible here, so the origin of expected constants cannot be audited from this chunk alone.
- The final `test_lasx_insert_128_hi` closes cleanly at line 17654, but any following tests or file-level closure after this chunk must be read from subsequent lines.
