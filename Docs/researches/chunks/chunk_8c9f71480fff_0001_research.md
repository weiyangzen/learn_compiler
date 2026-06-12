# Chunk Research: chunk_8c9f71480fff_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/s390x/vector.rs`
Line range: 1-6679

## Scope

This chunk covers the beginning of the s390x vector intrinsic module through the public wrapper layer and the beginning of its test module. The line range ends in the middle of `tests::test_vec_find_any_eq_or_0_idx_cc`, so later tests and any remaining declarations after line 6679 are intentionally treated as cross-chunk references.

## APIs And Types

The module defines unstable `stdarch_s390x` 128-bit vector types through `types!`: signed, unsigned, and boolean mask vectors for 8/16/32/64-bit integer lanes, plus `vector_float` and `vector_double`. It also implements conversions between Rust SIMD mask types and the s390x boolean mask vectors for 8/16/32-bit lanes.

The main exported API surface is a large set of `pub unsafe fn vec_*` wrappers. These expose C-style overloaded s390x builtins through Rust generics constrained by private traits in the internal `sealed` module. Covered families include arithmetic (`vec_neg`, `vec_add`, `vec_sub`, `vec_mul`, `vec_abs`, `vec_avg`, `vec_madd`, `vec_msub`), bit counting, min/max, rounding, logical operations, shifts/rotates, splat/generate-mask operations, permute/merge/reverse/pack/unpack operations, 128-bit add/sub/carry operations, Galois-field multiply-sum helpers, gather/scatter/select, floating-point data-class tests, string/find/compare-range operations, comparison predicates and reductions, extraction/insertion/promote, integer-float conversion helpers, copy-until-zero, and z16 NNP assist float16 conversion helpers.

The internal `sealed` module defines the overload contracts. Each trait, such as `VectorAdd`, `VectorLoad`, `VectorCompareRange`, or `VectorEqualityIdx`, maps a public generic wrapper to concrete implementations for supported vector types. The traits are intentionally private to the module, which prevents downstream crates from adding unsupported overloads.

The chunk declares an `unsafe extern "unadjusted"` block containing LLVM s390 and portable LLVM intrinsic bindings. These include vector shifts, permutes, sums, carry/borrow, find-any, length load/store, pack saturated, average, multiply-add, Galois-field, string search/compare, equality-index, nnp-assist, and portable floating min/max/rounding intrinsics.

Public constants `__VEC_CLASS_FP_*` provide the bit masks used by `vec_fp_test_data_class` and the convenience predicates `vec_all_nan`, `vec_all_numeric`, `vec_any_nan`, and `vec_any_numeric`.

## Control Flow

Most public functions are thin, inline, target-feature-gated dispatchers:

1. The public `vec_*` function receives typed vectors, immediates, or pointers.
2. Generic bounds select a private sealed trait implementation.
3. The implementation either calls an LLVM intrinsic binding, a Rust SIMD intrinsic from `crate::intrinsics::simd`, or a small local composition of shuffles, casts, reductions, bit operations, and `transmute`.
4. For condition-code intrinsics returning `PackedTuple<T, i32>`, implementations unpack the tuple and either return `(result, cc)` or write the condition code through a caller-supplied `*mut i32`.

The only substantial branching in this chunk is validation and const-time normalization. `validate_block_boundary` asserts that `vec_load_bndry` block sizes are powers of two from 64 through 4096. `genmasks` normalizes bit positions modulo lane width and treats `L > H` as a range ending at the lane maximum. `vec_msum_u128` validates that `D` is one of `0`, `4`, `8`, or `12`. Several immediate-based functions use `static_assert_uimm_bits!`.

Shift and rotate implementations explicitly reduce counts modulo lane width before using Rust SIMD shift/funnel operations, avoiding undefined behavior from oversized shift counts. Dynamic extract/insert helpers also modulo the lane index before calling `simd_extract_dyn` or `simd_insert_dyn`.

The test module begins at line 6050. It defines helper macros (`test_vec_1`, `test_vec_2`, and family-specific wrappers) and covers masks, arithmetic, absolute value, logical operations, rounding, whole-vector shifts, reverse/merge/permute, sqrt, and find-any/equality-index condition-code cases until the chunk ends mid-test.

## State And Data Representation

The module is essentially stateless. Persistent state is limited to type-level constants, const generic parameters, and compile-time masks. Runtime state is passed entirely through function arguments, return values, raw pointers, or condition-code output pointers.

Data is frequently represented as the same 128 bits under different lane types. `transmute` is used throughout to reinterpret between signed, unsigned, boolean, float, and raw integer representations. `PackedTuple<T, U>` is `repr(C, packed)` and models LLVM intrinsic returns that pair a vector result with a condition code.

`ShuffleMask<N>` and `ReverseMask<N>` build const SIMD shuffle masks for reverse, merge-high/low, even/odd lane selection, pack, and unpack. `genmask` and `genmasks` build byte and lane masks at compile time.

Pointer-facing APIs include unaligned load/store (`vec_xl`, `vec_xst`), length-limited load/store (`vec_load_len`, `vec_store_len`, packed-decimal rightmost load/store), block-boundary load (`vec_load_bndry` returning `MaybeUninit<T>`), gather/scatter element helpers, insert-and-zero, promote, and condition-code writes. These functions rely on caller-provided pointer validity.

## Dependencies

Internal dependencies:

- `crate::core_arch::simd::*` supplies Rust SIMD vector aliases and constructors used by tests and implementation helpers.
- `crate::intrinsics::simd::*` supplies operations such as `simd_add`, `simd_sub`, `simd_mul`, comparisons, reductions, casts, shuffles, FMA, bit operations, and dynamic extract/insert.
- `core::mem::transmute` and `MaybeUninit` are central to representation conversion and partial-vector semantics.
- `super::macros::*` supplies `types!`, `impl_vec_trait!`, `test_impl!`, and type-family macros such as `s_t_l!`, `t_u!`, `t_b!`, `l_t_t!`, `t_t_l!`, and `t_t_s!`.
- `stdarch_test::{assert_instr, simd_test}` is used only under tests for instruction selection checks and target-feature-enabled tests.

External compiler/architecture dependencies:

- LLVM s390 intrinsics via `#[link_name = "llvm.s390.*"]`.
- Portable LLVM numeric intrinsics such as `llvm.nearbyint`, `llvm.roundeven`, `llvm.minnum`, and `llvm.maxnum`.
- s390 target features: mostly `vector`, with selected APIs requiring `vector-enhancements-1`, `vector-enhancements-2`, `vector-packed-decimal`, or `nnp-assist`.

## Risks And Edge Cases

All public APIs in this chunk are `unsafe` and target-feature-gated. Callers must ensure the required CPU feature is available, raw pointers are valid for the load/store width or scalar element access, and condition-code output pointers are writable.

The implementation relies heavily on bit reinterpretation through `transmute`. This is appropriate for vector intrinsic bindings but makes type/layout assumptions critical. The `types!` macro and Rust SIMD ABI must preserve the expected 128-bit layout.

Several comments document known semantic or backend risks:

- Floating `vec_min`/`vec_max` use portable LLVM `minnum`/`maxnum` because the desired s390 intrinsics require `vector-enhancements-1`; the comments note the portable intrinsics have different semantics and reference an existing stdarch issue.
- Some comparison reductions are noted as non-optimal because of LLVM backend issues, but they are used to keep float comparisons available with only `vector`.
- `vec_srdb` uses `llvm.s390.vsrd` instead of an `llvm.fshr.i128` lowering path because the backend currently rewrites `fshr` to `fshl` in a problematic way.
- `vec_floate` cannot use the same poison shuffle mask as the C version, so it duplicates lanes after conversion.
- `VectorSigned` and `VectorUnsigned` note strong safety assumptions around float-to-integer SIMD casts; later tests outside this chunk also appear to discuss UB for negative float-to-unsigned conversions.
- `vec_test_mask` has an implementation comment saying its exact semantics are not well documented.
- `VectorPromote` zeroes a `MaybeUninit` vector before insertion because Rust does not support `MaybeUninit` SIMD element poison values, introducing an extra instruction compared with the C/LLVM model.

The `VectorPacks`, `VectorPacksu`, `VectorPacksCC`, `VectorPacksuCC`, `VectorMadd`, and related traits are annotated with `#[unstable(feature = "stdarch_powerpc", issue = "111145")]` inside this s390x module. This may be intentional reuse or a copy/paste inconsistency; it is visible in this chunk and should be checked during merged review.

The `validate_compare_range_imm` function is referenced through `const { validate_compare_range_imm };` in `VectorCompareRange` methods, but the visible code does not call it with `IMM`. This looks suspicious because it may not actually validate the const generic value; cross-checking compile behavior or later patches is recommended.

## Test Coverage Visible In This Chunk

Visible tests cover compile-time shuffle masks, generated masks, arithmetic wrapping behavior for sub/mul, abs/nabs, bitwise operations, floating round/floor/ceil/rint behavior including ties-to-even, whole-vector shifts, reverse bytes/elements, merge high/low, permute across multiple lane types including boolean masks, sqrt, and find-any equal/not-equal/index/condition-code cases.

The chunk stops before completing the find-any-or-zero condition-code test and before any later test cases. It therefore cannot confirm coverage for APIs declared earlier but tested after line 6679, such as 128-bit carry helpers, Galois-field operations, floating conversions, copy-until-zero, compare-range, extraction/insertion, nnp-assist helpers, and any final test module closure.

## Unresolved Cross-Chunk References

- Lines 6679 onward continue the `tests` module; this chunk ends before the current test function finishes.
- The rest of `vector.rs` after line 6679 may contain additional tests or helper declarations not covered here.
- `super::macros::*` is essential for macro expansion and overload matrices; only its visible use sites were considered here, not a full separate-file research pass.
- The final merged per-file report should reconcile the complete public API list with the remaining tail chunk, because this chunk likely declares most public APIs but not all test evidence.
- The final review should verify whether the `stdarch_powerpc` instability attributes on s390x traits and the apparent non-call to `validate_compare_range_imm(IMM)` are intentional.
