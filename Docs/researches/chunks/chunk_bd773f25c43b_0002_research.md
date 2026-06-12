# Chunk Research: chunk_bd773f25c43b_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/s390x/vector.rs`  
Line range: 6680-7616

## Scope

This chunk is the tail of the `#[cfg(test)]` test module for the s390x vector API. It starts inside `test_vec_find_any_eq_or_0_idx_cc`, then covers `test_vec_find_any_ne_or_0_idx_cc`, load/store boundary checks, and a large block of macro-generated and hand-written `#[simd_test]` cases. It ends with the closing brace of the test module.

The chunk does not define the public vector APIs; it validates APIs and sealed-trait implementations defined earlier in the same source file. Most tests require `#[simd_test(enable = "vector")]`, with narrower checks gated on `vector-enhancements-1` or `vector-enhancements-2`.

## APIs Exercised

- Find-any/equality index with condition code:
  - `vec_find_any_eq_or_0_idx_cc` is partially visible from the previous test and validates condition codes `2` and `3` plus index vector outputs.
  - `vec_find_any_ne_or_0_idx_cc` validates all four visible condition-code classes: zero found before match (`0`), not-equal match (`1`), both match and zero conditions (`2`), and no match/no zero (`3`).
- Memory and boundary APIs:
  - `vec_xl::<vector_unsigned_int>` loads a vector from a byte offset into a `u32` array, including an unaligned `2` byte offset.
  - `vec_xst` stores a vector at byte offsets `0` and `2`, validating byte-level placement across `u32` elements.
  - `__lcbb::<64>` returns byte counts to a 64-byte boundary, capped at 16 bytes.
- Packing, unpacking, average, rotate, arithmetic, and multiply helpers:
  - Macro tests cover `vec_pack`, `vec_packs`, `vec_packsu`, `vec_rl`, `vec_unpackh`, `vec_unpackl`, `vec_avg`, `vec_checksum`, `vec_add_u128`, `vec_mule`, `vec_mulo`, `vec_mulh`, and `vec_gfmsum`.
  - Hand-written tests cover `vec_addc_u128`, `vec_subc_u128`, `vec_gfmsum_128`, and `vec_msum_u128`.
- Selection, gather, floating-point class, and mask APIs:
  - `vec_sel` uses a boolean mask produced by `simd_eq`.
  - `vec_gather_element::<_, 0>` replaces one element of a vector from a pointer plus per-lane byte offsets.
  - `vec_fp_test_data_class`, `vec_all_nan`, `vec_any_nan`, `vec_all_numeric`, and `vec_any_numeric` validate NaN, zero, infinity, and normal classification behavior.
  - `vec_test_mask` validates condition-code-style integer results for bit-mask tests.
- String/search/copy APIs:
  - `vec_search_string_cc` and `vec_search_string_until_zero_cc` are gated on `vector-enhancements-2`; both inspect the result byte at lane `7` and the returned condition code.
  - `vec_cp_until_zero` and `vec_cp_until_zero_cc` copy vectors through the first zero element and optionally return a condition code.
- Conversion and extension APIs:
  - `vec_doublee`, `vec_floate`, `vec_extend_s64`, `vec_signed`, and `vec_unsigned` are tested for lane selection, NaN/infinity propagation, truncation toward zero, and sign extension from smaller signed vectors.
- Shift/compare/range APIs:
  - `vec_sld`, `vec_sldw`, `vec_sldb`, and `vec_srdb` validate byte/word/bit double-vector shifts with immediate constants.
  - Local constants `GT`, `LT`, and `EQ` encode compare-range predicates and feed `vec_cmprg`, `vec_cmpnrg`, `vec_cmprg_idx`, `vec_cmpnrg_idx`, `vec_cmprg_or_0_idx`, and `vec_cmpnrg_or_0_idx`.
  - Floating-point compare wrappers `vec_cmpgt`, `vec_cmpge`, `vec_cmplt`, `vec_cmple`, `vec_cmpeq`, and `vec_cmpne` are checked for expected NaN semantics.
  - Floating-point `vec_max` and `vec_min` are tested for NaN selection behavior on `f32x4` and `f64x2`.
- Multiply-add and element APIs:
  - `vec_meadd`, `vec_moadd`, `vec_mhadd`, and `vec_mladd` validate unsigned and signed multiply-add variants.
  - `vec_extract`, `vec_insert`, `vec_promote`, and `vec_insert_and_zero` validate indexed element access, insertion, and vector construction.

## Control Flow

The control flow is flat test execution. Each `#[simd_test]` function constructs vectors, calls one or more unsafe vector intrinsics/wrappers, then asserts exact vector lanes or returned integer condition codes.

The macro-generated cases flow through `test_vec_1!` and `test_vec_2!` defined earlier in the test module. Those macros convert portable SIMD test vectors into the s390x vector wrapper types, call the named unsafe API, convert the result back into a portable SIMD value, and assert equality. Because of this, many APIs in this chunk share a uniform testing pattern even though their implementations are unrelated.

The hand-written tests are used where the API has extra state, pointer input, returned tuples, immediate const parameters, or lane values that cannot be expressed cleanly through the two generic test macros. Examples include condition-code tuple returns, byte-offset loads/stores, pointer-based gather/insert-and-zero, and `MaybeUninit` from `vec_promote`.

## State and Data

- Test state is local to each test function. There is no persistent mutable module state.
- Vector state is represented by s390x vector wrapper constructors such as `vector_unsigned_int([...])`, `vector_signed_short([...])`, `vector_double([...])`, and portable SIMD constructors such as `u32x4::new` through test macros.
- Returned condition codes are stored in local integers or returned tuple elements; `vec_fp_test_data_class` mutates a local `cc` through a raw mutable pointer.
- Pointer-dependent tests use stack arrays or references:
  - `vec_xl` and `vec_xst` read/write stack arrays with byte offsets.
  - `__lcbb` uses a statically allocated `#[repr(align(64))]` array to make boundary expectations deterministic.
  - `vec_gather_element` reads from stack arrays via raw pointers.
  - `vec_insert_and_zero` reads a scalar through a raw pointer.
- `vec_promote` returns `MaybeUninit<vector_unsigned_int>` and the test immediately calls `assume_init()` after invoking the target API.

## Dependencies

- Depends on the surrounding test module imports and helper macros, especially `simd_test`, `test_vec_1!`, `test_vec_2!`, `s_t_l!`, vector constructors, `as_array`, and portable SIMD aliases such as `u32x4`, `f32x4`, and `f64x2`.
- Depends on earlier public wrappers and sealed traits in this file for every `vec_*` API invoked here.
- Depends on s390x target-feature availability:
  - Most tests require `vector`.
  - `test_vec_bperm_u128` and `test_vec_msum_u128` require `vector-enhancements-1`.
  - `test_vec_search_string_cc`, `test_vec_search_string_until_zero_cc`, `test_vec_sldb`, and `test_vec_srdb` require `vector-enhancements-2`.
- Depends on compiler intrinsics and SIMD operations used by earlier implementations, including `simd_eq`, casts/transmutes, instruction wrappers such as `vcksm`, `vgfmg`, `vbperm`, and vector string/range instructions.

## Risks and Edge Cases

- The chunk starts mid-test at line 6680, so the first visible assertions depend on setup and comments from the previous chunk. A merged report must not treat lines 6680-6692 as a standalone test definition.
- Several tests assert condition-code values (`0`, `1`, `2`, `3`) whose meanings are API-specific and hardware-instruction-specific. These are high-value regression tests but also brittle if wrapper semantics are intentionally adjusted.
- Byte-offset load/store tests intentionally use unaligned offsets. Their correctness depends on the implementation using byte addressing and unaligned vector reads/writes, not element-index addressing.
- `vec_floate` intentionally ignores lanes `1` and `3`; the test only validates lanes `0` and `2`, matching the local note that the Rust implementation initializes lanes that are poison in the C version.
- Floating-point comparison, min, max, and classification tests encode specific NaN behavior. These tests are sensitive to any change from IEEE/LLVM SIMD behavior to architecture-specific floating-point instruction behavior.
- `vec_unsigned` includes a note that converting negative floating-point values is UB and only tests non-negative inputs.
- Pointer-based tests are safe only because the arrays and references are local, aligned enough for the operation being modeled, and have sufficient length for the byte offsets used.
- Immediate-argument tests such as `vec_msum_u128::<0|4|8|12>`, `vec_sld::<_, 4>`, `vec_sldw::<_, 1>`, `vec_sldb::<_, 4>`, and `vec_srdb::<_, 4>` cover valid immediates but do not test compile-time rejection of invalid immediates.
- Some expected values for Galois-field operations, bit permutations, and multiply-high operations are opaque constants. They provide regression coverage but require cross-checking with earlier implementation chunks or ISA documentation to explain derivation.

## Unresolved Cross-Chunk References

- The definitions of the public wrappers and their sealed traits are outside this chunk. The merge should connect these tests to earlier implementation chunks for `VectorPack`, `VectorPacks`, `VectorPacksu`, `VectorMule`, `VectorMulo`, `VectorMulh`, `VectorGfmsum`, `VectorCompareRange`, `VectorComparePredicate`, `VectorEquality`, `VectorExtract`, `VectorInsert`, `VectorPromote`, and related traits.
- The first test fragment for `vec_find_any_eq_or_0_idx_cc` starts before line 6680; prior cases and the function header are in the previous chunk.
- The test macros `test_vec_1!` and `test_vec_2!` are defined earlier in the test module and are required to understand the many compact macro invocations in this chunk.
- The exact semantics of condition-code tuples returned by find-any, string search, copy-until-zero, range compare, and floating-point class APIs are implemented earlier and should be reconciled with the expected condition-code assertions here.
- The module closing brace at line 7616 implies this chunk completes the test module. Any merged per-file report should identify whether later chunks exist for post-test code; from this slice, no later code is visible.
