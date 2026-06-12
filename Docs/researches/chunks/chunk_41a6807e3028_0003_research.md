# Chunk Research: chunk_41a6807e3028_0003

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/neon/generated.rs`
Line range: 12287-18275

## Scope And Purpose

This chunk is a generated AArch64 NEON intrinsic implementation slice. It exposes many public Rust wrappers for Arm NEON operations, mostly by delegating to LLVM AArch64 NEON intrinsics, Rust portable SIMD operations, or previously defined lower-level NEON wrappers.

The range starts inside the tail of the preceding `vmaxvq_f32` implementation and then covers:

- Horizontal max/min reductions and floating-point minimum-number variants.
- Multiply, multiply-accumulate, multiply-subtract, widening/narrowing move, and polynomial multiply helpers.
- Floating-point extended multiply (`vmulx*`) and scalar/vector negation.
- Pairwise add/max/min families with endian-specific implementations.
- Saturating absolute value, add, negate, doubling multiply, rounding multiply, shift, and narrow families.

All visible exported functions are `#[inline]` and target AArch64 NEON-related CPU features via `#[target_feature]`. Most are stable under `neon_intrinsics`; RDM functions use `rdm_intrinsics`; fp16-only functions are either stable under `stdarch_neon_fp16` or still unstable under `stdarch_neon_f16`.

## APIs And Exported Surface

The chunk exports public intrinsic functions whose names mirror Arm C intrinsic names. Important API groups include:

- Lines 12287-12413: tail of `vmaxvq_f32`, then `vmaxvq_f64` and integer horizontal maximum reductions `vmaxv_*` / `vmaxvq_*` for signed and unsigned 8/16/32-bit vectors.
- Lines 12422-12783: `vmin_f64`, `vminq_f64`, `vminh_f16`, `vminnm*`, `vminnmv*`, `vminv*`, and integer `vminv_*` / `vminvq_*` horizontal minimum reductions.
- Lines 12792-13245: floating multiply-add/subtract `vmla*_f64`, `vmls*_f64`, plus high-half widening multiply-add and multiply-subtract families `vmlal_high_*` and `vmlsl_high_*`, including lane, laneq, scalar, signed, and unsigned forms.
- Lines 13256-13361: high-half widen and narrow move helpers `vmovl_high_*` and `vmovn_high_*`.
- Lines 13370-14145: floating multiply and extended multiply families: `vmul*_f64`, `vmul*_f16`, scalar lane helpers, `vmull_high_*`, `vmull_high_p*`, `vmull_p64`, `vmulx*`, `vmulxs_*`, `vmulxd_*`, and fp16 scalar `vmulxh_*`.
- Lines 14155-14201: negation helpers `vneg_f64`, `vnegq_f64`, `vneg_s64`, `vnegq_s64`, `vnegd_s64`, and fp16 `vnegh_f16`.
- Lines 14210-16050: pairwise operations `vpadd*`, `vpmax*`, `vpmaxnm*`, `vpmin*`, and `vpminnm*`, with duplicate public names guarded by mutually exclusive `#[cfg(target_endian = "little")]` and `#[cfg(target_endian = "big")]`.
- Lines 16069-16243: saturating absolute and add scalar/vector wrappers `vqabs*` and `vqadd*`.
- Lines 16260-16884: signed saturating doubling multiply accumulate/subtract/long/high/scalar helpers `vqdmlal*`, `vqdmlsl*`, `vqdmulh*`, and `vqdmull*`.
- Lines 16900-17135: saturating narrow move and saturating negate helpers `vqmovn_high_*`, `vqmovn*`, `vqmovun*`, and `vqneg*`.
- Lines 17145-17653: RDM feature functions `vqrdmlah*`, `vqrdmlsh*`, and `vqrdmulh*`.
- Lines 17662-18275: saturating rounding shift and saturating shift/narrow helpers `vqrshl*`, `vqrshrn*`, `vqrshrun*`, `vqshl*`, `vqshlu*`, `vqshrn_high_*`, and `vqshrnd_n_s64`.

The functions use const generic lane or shift parameters where the hardware instruction requires an immediate. These parameters are constrained with `static_assert!` or `static_assert_uimm_bits!`, and many functions retain `#[rustc_legacy_const_generics(...)]` for compatibility with the historical intrinsic call syntax.

## Control Flow

Runtime control flow is shallow. Each public wrapper performs one of a small set of patterns:

- Declare an `unsafe extern "unadjusted"` LLVM intrinsic binding with an AArch64 `link_name`, then call it immediately.
- Use Rust SIMD operators such as `simd_reduce_max`, `simd_reduce_min`, `simd_add`, `simd_sub`, `simd_mul`, `simd_neg`, `simd_cast`, `simd_shuffle!`, or `simd_reduce_add_ordered`.
- Compose existing intrinsics by extracting high lanes with `vget_high_*`, duplicating scalar or lane values with `vdup*`, calling a low-half/widening/narrowing helper, then combining results with `vcombine_*`.
- For scalar forms, duplicate the scalar into a vector, call the vector intrinsic, and extract lane 0.

Compile-time configuration is significant. Big-endian pairwise functions reverse lane order before and after the operation to preserve Rust/Arm lane semantics, while little-endian versions generally call the LLVM intrinsic or direct SIMD shuffle pattern. fp16 functions are excluded on `target_arch = "arm64ec"`. Some instruction assertions are gated to little-endian or non-MSVC test targets.

## State And Data Effects

These functions do not maintain module-local mutable state and do not perform I/O. Their observable effects are pure value transformations on scalar and vector inputs, subject to target CPU feature requirements and the exact arithmetic semantics of Arm NEON instructions.

Important semantic state carried through values includes:

- Floating-point NaN behavior differences between ordinary min/max (`fmin`, `fmax`) and minimum/maximum-number variants (`fminnm`, `fmaxnm`).
- Saturation behavior for `vq*` families, including signed, unsigned, signed-to-unsigned, rounding, doubling, narrowing, and high-half forms.
- Lane numbering and vector layout, especially for lane-immediate wrappers and big-endian pairwise implementations.
- High-half operation semantics for `*_high_*` functions, where only the upper half of 128-bit operands is consumed and combined with an accumulator or low-half destination.
- Immediate shift bounds, which vary by element width and are enforced at compile time.

## Dependencies And Integration Points

The chunk depends on definitions provided earlier in the same module or surrounding `core_arch` infrastructure:

- NEON vector/scalar type aliases such as `float64x2_t`, `int16x8_t`, `uint32x4_t`, `poly64x2_t`, `p64`, `p128`, and `f16`.
- Rust SIMD intrinsics and macros: `simd_add`, `simd_sub`, `simd_mul`, `simd_neg`, `simd_cast`, `simd_reduce_*`, `simd_shuffle!`, and `transmute`.
- Assertion and compatibility helpers: `static_assert!`, `static_assert_uimm_bits!`, and `#[rustc_legacy_const_generics]`.
- Neighboring NEON wrappers outside or earlier in the file, including `vdup*`, `vget_lane*`, `vgetq_lane*`, `vget_high_*`, `vcombine_*`, low-half `vmlal_*`, `vmlsl_*`, `vmull_*`, `vqadd*`, `vqsub*`, `vqdmull*`, `vqmovn*`, `vqmovun*`, `vqshl*`, `vqrshrn*`, and `vqshrn*`.
- LLVM AArch64 intrinsic symbols such as `llvm.aarch64.neon.fmin*`, `fmax*`, `fmulx*`, `pmull64`, `sqabs`, `sqadd`, `sqdmull*`, `sqrdmlah*`, `sqrdmlsh*`, `sqshl`, and `sqshrn`.

Feature dependencies are encoded directly with attributes: most APIs require `neon`, fp16 APIs require `neon,fp16`, polynomial 64-bit multiply requires `neon,aes`, and RDM rounding multiply accumulate/subtract APIs require `rdm`.

## Risks And Failure Modes

- Boundary truncation: the range starts inside the preceding `vmaxvq_f32` function, so its doc attributes and function signature are outside this chunk.
- Boundary truncation at the end: the chunk ends after `vqshrnd_n_s64`; the unsigned sibling `vqshrnd_n_u64` starts immediately afterward and is outside this report.
- Lane immediate correctness is critical. Wrong `static_assert_uimm_bits!` widths or lane extraction helpers would compile for some calls but select the wrong hardware lane.
- Big-endian paths are more fragile than little-endian paths because they manually reverse vectors around pairwise operations. Any missing reversal would produce lane-order bugs without changing types.
- Many scalar `vq*` wrappers depend on duplicate-call-and-extract idioms. If the vector helper has different scalar codegen or saturation behavior than the intended scalar LLVM intrinsic, the wrapper could be semantically or performance sensitive.
- Saturating, rounding, doubling, and narrowing instructions have edge-case behavior around signed minimum values, overflow, and shift bounds. The wrappers rely on LLVM/Arm semantics and compile-time immediate checks rather than local software emulation.
- fp16 APIs have mixed stability and target exclusions. Callers must account for unstable `stdarch_neon_f16` APIs and the `arm64ec` exclusion.
- `#[cfg_attr(test, assert_instr(...))]` verifies expected code generation only under specific test configurations; some endian, target-env, or feature combinations are not asserted in the same way.

## Unresolved Cross-Chunk References

- The complete `vmaxvq_f32` implementation begins before line 12287.
- The `vqshrnd_n_u64` and following saturating shift-right narrow APIs continue after line 18275.
- Type aliases, imports, SIMD helper macros, assertion macros, and most base vector intrinsics are declared outside this line range.
- The generated source provenance and any script/template that produced these wrappers are outside this chunk.
- Cross-file consumers in `stdarch` tests and public `core::arch::aarch64` re-exports are outside this chunk, so this report does not verify call-site coverage or merged API documentation.
