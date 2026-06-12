# Chunk Research: chunk_ba5ff33ca796_0004

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512fp16.rs`
Line range: 15785-22171

## Scope

This chunk covers the tail of the public AVX512-FP16 conversion API surface, the file's `unsafe extern "unadjusted"` LLVM intrinsic declarations, and the beginning of the `#[cfg(test)] mod tests` block. The public API lines are a narrow continuation of conversion wrappers from half precision to unsigned 64-bit integers, single precision, double precision, scalar `f16`, and 16-bit integer/vector forms. The rest of the chunk is infrastructure: LLVM intrinsic bindings and unit tests for a much wider set of AVX512-FP16 operations declared across this file.

The range starts mid-context at line 15785, immediately after a closing brace from the prior chunk, and ends at line 22171 inside `test_mm256_maskz_rsqrt_ph`; the test body and later tests continue outside this chunk.

## APIs And Bindings

Public wrappers in this chunk:

- `_mm512_mask_cvttph_epu64`, `_mm512_maskz_cvttph_epu64`, `_mm512_cvtt_roundph_epu64`, `_mm512_mask_cvtt_roundph_epu64`, and `_mm512_maskz_cvtt_roundph_epu64` convert packed half-precision values to packed unsigned 64-bit integers with truncation. They use `vcvttph2uqq_512`, `__mmask8`, `__m128h` input, and `__m512i` output.
- `_mm_cvtxph_ps`, `_mm_mask_cvtxph_ps`, `_mm_maskz_cvtxph_ps`, `_mm256_*`, and `_mm512_*` convert packed half values to packed `f32` vectors. The 128-bit and 256-bit variants require `avx512fp16,avx512vl`; the 512-bit variants require `avx512fp16`. Round/SAE 512-bit variants validate `SAE` with `static_assert_sae!`.
- `_mm_cvtsh_ss`, `_mm_mask_cvtsh_ss`, `_mm_maskz_cvtsh_ss`, and round/SAE variants convert the low half scalar in `b` into the low `f32` lane while preserving upper `a` lanes or using `src` for masked-off lane 0.
- `_mm_cvtph_pd`, `_mm256_cvtph_pd`, `_mm512_cvtph_pd`, and mask/maskz/round variants convert half values to `f64` vectors through `vcvtph2pd_*`.
- `_mm_cvtsh_sd`, `_mm_mask_cvtsh_sd`, `_mm_maskz_cvtsh_sd`, and round/SAE variants convert the low half scalar to the low `f64` lane while preserving the upper `a` lane.
- `_mm_cvtsh_h`, `_mm256_cvtsh_h`, and `_mm512_cvtsh_h` are unstable `const fn` APIs returning the low `f16` lane via `simd_extract!`.
- `_mm_cvtsi128_si16` extracts the low `i16` lane from `__m128i`; `_mm_cvtsi16_si128` inserts an `i16` into lane 0 of an otherwise-zero `i16x8` and transmutes it to `__m128i`.

The extern block at lines 16468-16836 declares the LLVM intrinsic layer used by this file. It includes compare/comi intrinsics, arithmetic and scalar arithmetic (`vadd*`, `vsub*`, `vmul*`, `vdiv*`), complex multiply and complex FMA forms, vector/scalar FMA, reciprocal/rsqrt/sqrt, min/max, getexp/getmant/rndscale/scalef/reduce/fpclass, integer-to-half conversions, half-to-integer conversions with rounding or truncation, float/double-to-half conversions, and half-to-float/double conversions. Several declarations expose mask, maskz, mask3, SAE, or rounding operands directly.

## Control Flow

The public wrapper flow is intentionally shallow:

- Full-mask convenience functions call the corresponding mask form with an all-ones mask and either zero or undefined destination values, depending on whether inactive lanes can be ignored.
- Maskz functions call mask forms with zero vectors such as `_mm512_setzero_si512`, `_mm512_setzero_ps`, `_mm_set_sd(0.0)`, or `_mm_set_ss(0.0)` as the inactive-lane source.
- Round/SAE variants call `static_assert_sae!(SAE)` and pass the const generic to the LLVM intrinsic. Non-round 512-bit forms pass `_MM_FROUND_CUR_DIRECTION`.
- Unsafe blocks are limited to ABI calls, lane extraction/insertion, and `transmute` across SIMD integer/vector wrapper representations.

The extern declarations have no Rust control flow, but they define the ABI boundary that the wrappers rely on. The test module is linear test code: construct deterministic vectors, call one intrinsic wrapper, and compare with expected vectors or masks using `assert_eq_m128h`, `assert_eq_m256h`, `assert_eq_m512h`, scalar `assert_eq!`, or related typed helpers.

## Test Coverage In This Chunk

The visible test module begins at line 16840 and imports `crate::core_arch::x86::*`, pointer helpers, and `stdarch_test::simd_test`. It defines local complex-half constructors `_mm_set1_pch`, `_mm256_set1_pch`, and `_mm512_set1_pch`.

Visible tests cover these groups:

- Constructors, splats, reverse constructors, zero constructors, casts between half, integer, single, and double vectors, widening casts, and zero-extension helpers.
- Packed/scalar comparisons and ordered/unordered COMI-style scalar compare helpers.
- Aligned/unaligned loads and stores, scalar half loads/stores, masked scalar load/store behavior, and `_mm_move_sh` variants.
- Packed and scalar add/sub/mul/div, including mask, maskz, and 512-bit round variants.
- Complex packed/scalar multiply families: `mul`, `fmul`, conjugated `cmul`/`fcmul`, absolute value, and explicit conjugation helpers.
- Complex FMA families: `fmadd`, `fcmadd`, scalar complex forms, mask, mask3, maskz, and round variants.
- Real half FMA families: `fmadd`, `fmsub`, `fnmadd`, `fnmsub`, `fmaddsub`, and `fmsubadd`, across 128/256/512-bit packed forms, scalar `_sh` forms, masks, mask3, maskz, and round variants.
- Reciprocal and reciprocal-square-root tests begin near the end; visible complete coverage includes `rcp` packed/scalar variants and the start of `rsqrt` packed variants. The final visible line starts `test_mm256_maskz_rsqrt_ph`, whose body continues in the next chunk.

## State And Data Effects

The public wrappers are value-level SIMD operations. They do not mutate global state or perform memory I/O. Observable behavior is encoded in their return vector or scalar value, mask behavior, target-feature requirement, and exception/rounding behavior forwarded to LLVM.

Mask semantics are a key state-like contract:

- Writemask variants preserve `src` in inactive lanes.
- Zeromask variants provide a zero source so inactive lanes become zero.
- Scalar `_sh`, `_ss`, and `_sd` forms only compute or mask lane 0; upper lanes are copied from `a`, `src`, or zero according to the intrinsic's documented rule.
- Conversion wrappers using `transmute` preserve the bit-level layout between SIMD lane vectors and public `__m*` wrapper types.

The test code has local mutable state only for memory-load/store checks: stack vectors or arrays are addressed through `addr_of!`, `addr_of_mut!`, `as_ptr`, and `as_mut_ptr`. Those tests verify pointer-facing APIs but do not introduce persistent state outside each test.

## Dependencies

- Rust SIMD wrapper types and lane vector types: `__m128h`, `__m256h`, `__m512h`, `__m128`, `__m256`, `__m512`, `__m128d`, `__m256d`, `__m512d`, `__m128i`, `__m512i`, `i16x8`, `i16x16`, `i16x32`, `u16x8`, `u16x16`, `u16x32`, `i32x4`, `i32x8`, `i32x16`, `u32x4`, `u32x8`, `u32x16`, `i64x2`, `i64x4`, `i64x8`, `u64x2`, `u64x4`, and `u64x8`.
- Mask and rounding infrastructure: `__mmask8`, `__mmask16`, `__mmask32`, `_MM_FROUND_CUR_DIRECTION`, `_MM_FROUND_NO_EXC`, `_MM_FROUND_TO_NEAREST_INT`, `static_assert_sae!`, and const-generic legacy ordering attributes.
- Compiler and stdarch internals: `#[target_feature]`, `#[stable]`, `#[unstable]`, `#[rustc_const_unstable]`, `#[cfg_attr(test, assert_instr(...))]`, `simd_extract!`, `simd_insert!`, `transmute`, and vector zero constants.
- LLVM x86 intrinsic names declared with `#[link_name = "..."]`; correctness depends on the signatures matching LLVM's expected ABI exactly.
- Test-only dependencies: `stdarch_test::simd_test`, typed assertion helpers, and pointer helpers from `crate::ptr`.

## Risks And Invariants

- The LLVM `extern "unadjusted"` signatures are high-risk contract points. Any mismatch in lane type, mask width, return type, rounding operand, or link name can compile incorrectly, fail codegen, or produce wrong machine instructions.
- Mask widths vary by operation width and semantic grouping. Half vectors usually use `__mmask8`, `__mmask16`, or `__mmask32`, while complex packed half operations often mask complex pairs with fewer bits. Copying a wrapper pattern without adjusting mask width would silently alter inactive-lane behavior.
- Round/SAE const generics must remain validated by `static_assert_sae!`; otherwise invalid immediates could reach LLVM or produce incorrect instruction encodings.
- The public wrappers rely on exact source/zero defaults. Using undefined values is only safe where inactive lanes are fully masked-in or ignored.
- Scalar forms have subtle upper-lane preservation rules. Tests in this chunk repeatedly check that only the low lane changes for `_sh`, `_ss`, and `_sd` operations.
- Several APIs in the public tail are stable under `stdarch_x86_avx512fp16`, while `_mm*_cvtsh_h` are still unstable under `stdarch_x86_avx512_f16`; this mixed stability is intentional and should not be flattened accidentally.
- Test coverage is pattern-heavy and deterministic, but most values are simple small numbers. It validates wrapper wiring, mask preservation, and lane placement more than exceptional FP behavior, NaNs, overflow, or exact reciprocal approximation corner cases.

## Unresolved Cross-Chunk References

- The first visible line is the closing brace of a public wrapper begun before line 15785. The complete context for that preceding conversion API is in the prior chunk.
- `_mm512_mask_cvttph_epu64` and related wrappers rely on `vcvttph2uqq_512`, which is declared later in this same chunk, but their sibling signed/unsigned conversion wrappers and naming patterns are split across earlier chunks.
- The test module references many public APIs defined before this range, including constructors, casts, compares, loads/stores, arithmetic, complex operations, and FMA families. This chunk contains tests for them, not their implementations.
- The test module continues after line 22171. The visible `test_mm256_maskz_rsqrt_ph` starts at the final line but its body and following rsqrt/sqrt/min/max/etc. tests are outside this chunk.
- Assertion helpers such as `assert_eq_m128h`, `assert_eq_m256h`, and `assert_eq_m512h` are not defined in this chunk; they are shared test infrastructure elsewhere in the file or crate.
- The extern block's declarations are consumed by wrappers throughout the whole source file, not only by wrappers in this chunk. A full call graph requires cross-chunk reconciliation.
