# Chunk Research: chunk_32a406903d3a_0003

Source path: `sources/rust/library/stdarch/crates/core_arch/src/mips/msa.rs`
Line range: 15323-18403

## Scope

This chunk is the final slice of `msa.rs` and is entirely inside the file's `#[cfg(test)] mod tests` block. It contains 173 active MIPS MSA SIMD tests, all declared as `unsafe fn test_msa_*` and annotated with `#[simd_test(enable = "msa")]`, plus two commented-out test cases tied to an LLVM immediate-sign bug.

The covered tests exercise wrapper intrinsics from `__msa_maxi_u_*` through `__msa_xori_b`. The intrinsic definitions and LLVM extern bindings are outside this chunk, earlier in the same file; this range only constructs vectors, calls the public wrappers, transmutes between test vector types and MSA vector types, and checks expected results with `assert_eq!`.

## APIs And Behaviors Covered

The active tests cover these intrinsic families:

- Max/min operations: unsigned immediate max, absolute-value minimum, signed/unsigned vector minimum, signed/unsigned immediate minimum.
- Remainder/modulo and move: signed and unsigned modulo across byte/halfword/word/doubleword lanes, plus `__msa_move_v`.
- Multiply/subtract and multiply: `msub_q`, `msubr_q`, `msubv`, `mul_q`, `mulr_q`, and `mulv`, including fixed-point-style rounded variants for halfword/word lanes.
- Bit counting and logical operations: `nloc`, `nlzc`, `nor_v`, `nori_b`, `or_v`, `ori_b`, `pcnt`, `xor_v`, and `xori_b`.
- Packing and permutation: `pckev`, `pckod`, `shf`, `sld`, `sldi`, `splat`, `splati`, and `vshf`.
- Shift operations: variable and immediate left shifts, arithmetic right shifts, arithmetic right shifts with rounding, logical right shifts, and logical right shifts with rounding.
- Saturation and subtraction: signed/unsigned saturation, signed and unsigned saturating subtract, mixed signed/unsigned saturating subtract variants, wrapping subtract, and immediate subtract.
- Store operations: `__msa_st_b`, `__msa_st_h`, `__msa_st_w`, and `__msa_st_d` write vector contents into stack arrays through raw `*mut u8` pointers.

The tests use `i8x16`, `i16x8`, `i32x4`, `i64x2`, `u8x16`, `u16x8`, `u32x4`, and `u64x2` test vectors as lane-level expected-value fixtures. Calls to the actual MSA wrappers use `mem::transmute` to convert between those portable SIMD test-vector values and the MIPS-specific `v16i8`, `v8i16`, `v4i32`, `v2i64`, `v16u8`, `v8u16`, `v4u32`, and `v2u64` types defined earlier in the file.

## Control Flow

Each active test follows a direct fixture pattern:

1. Build one to three input vectors or, for store tests, a vector plus a mutable stack array.
2. Build an expected result vector or expected array.
3. Call exactly one MSA wrapper intrinsic, often with a const generic immediate.
4. Convert the wrapper result back into the test vector type using `mem::transmute`.
5. Compare with `assert_eq!`.

There is no looping, branching, helper dispatch, or shared mutable fixture setup in this chunk. The only control-flow gating is provided by the `#[simd_test(enable = "msa")]` harness, which ensures these tests are compiled/run with the `msa` target feature. The file closes immediately after `test_msa_xori_b`, so this chunk also contains the closing brace for the test module and the source file.

## State And Data Effects

Most tests are pure with respect to Rust-visible state: they allocate local vector values, call an unsafe intrinsic wrapper, and compare the returned vector. State is limited to stack-local values.

The four store tests are the exception. They initialize local arrays of lane element type, pass `arr.as_mut_ptr() as *mut u8` to the corresponding store intrinsic with zero offset, and assert that the array contents match the input vector. These tests validate memory writes and depend on correct pointer casting, element layout, and byte ordering for MSA stores.

The tests intentionally include edge values such as `i8::MIN`, `i8::MAX`, `i16::MIN`, `i16::MAX`, `i32::MIN`, `i32::MAX`, `i64::MIN`, `i64::MAX`, `u8::MAX`, `u16::MAX`, `u32::MAX`, and `u64::MAX`. These fixtures target wraparound, signedness, saturation, rounding, and boundary-lane behavior.

## Dependencies

- The test module setup appears earlier in this file at `mod tests`; it imports `stdarch_test::simd_test` and the portable SIMD aliases used by the fixtures.
- `crate::mem` is imported near the top of the file and supplies the `mem::transmute` calls used throughout the tests.
- The MIPS-specific vector types and public wrapper intrinsics are defined earlier in `msa.rs`; the wrappers in turn call LLVM MIPS MSA intrinsics declared in the file's `unsafe extern "C"` block.
- The tests depend on the `stdarch_test` harness and an environment capable of compiling and executing MIPS MSA target-feature tests.
- Immediate-taking intrinsics are exercised through Rust const generic parameters such as `<5>`, `<-3>`, `<2>`, `<37>`, `<120>`, `<156>`, and `<216>`, so these tests also depend on wrapper-level immediate range enforcement outside this chunk.

## Risks And Invariants

- These are unsafe tests because the target intrinsics and transmute boundaries are unsafe. The key invariant is that each test vector type has the same lane count, lane width, and 128-bit layout as the MSA vector type it is transmuted into or out of.
- The fixture expectations encode lane ordering. Any change in vector construction order, MSA lane numbering, or endianness assumptions could make the expected vectors misleading.
- Store tests use raw byte pointers derived from typed arrays. They rely on valid stack storage, correct alignment accepted by the intrinsic, a zero offset, and no out-of-bounds write.
- Several tests check overflow-adjacent behavior: wrapping subtract, saturating subtract, saturation to signed/unsigned bounds, rounded shifts, and fixed-point multiply/subtract. These expected constants should be treated as semantic contract tests, not arbitrary examples.
- Immediate operands must stay in the valid range expected by the corresponding intrinsic wrapper and LLVM intrinsic. A wrong immediate width may fail compile-time validation or silently test a different machine instruction encoding.
- The commented FIXME blocks show known sensitivity around negative immediates for 64-bit target types. Re-enabling those tests without checking LLVM behavior would risk test failures unrelated to this Rust wrapper code.

## Unresolved Cross-Chunk References

- The chunk starts inside a commented-out `test_msa_maxi_s_d` block. The FIXME heading and first lines of that disabled test are in the previous chunk; this chunk only contains its tail comment and disabled assertion.
- The active tests depend on intrinsic definitions from lines before the test module, especially the wrappers beginning around `__msa_maxi_u_b` and continuing through `__msa_xori_b`.
- The exact implementation of `#[simd_test(enable = "msa")]`, the portable SIMD test aliases, and target-feature dispatch behavior are outside this source file.
- The disabled `test_msa_mini_s_d` block references LLVM review `D59884`; the underlying compiler behavior and whether it is still current are not resolved inside this chunk.
- Earlier tests in the same `mod tests` cover the first half of the MSA API. This chunk does not establish complete per-file test coverage by itself; it is only the tail test range.
