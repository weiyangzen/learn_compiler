# Chunk Research: chunk_9e6849cb93b7_0006

Source path: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 35057-41931

## Scope

This chunk is a generated block of Arm NEON intrinsic wrappers. It begins in the tail of the unsigned pairwise add-and-accumulate-long family and continues through pairwise add/long-add/max/min, saturating absolute/add/multiply/narrow/negate/shift/subtract, rounding add-high-narrow, and the start of reciprocal-estimate wrappers. The visible code is almost entirely public `pub fn` intrinsic APIs with architecture, endian, feature-stability, and instruction-assertion attributes.

The chunk is partial: it starts immediately after signed `vpadal*` code from the prior chunk and ends just after `vrecpeq_f32`, before the unsigned reciprocal-estimate family visible in the next chunk.

## Public API Families

- `vpadal_u8`, `vpadalq_u8`, `vpadal_u16`, `vpadalq_u16`, `vpadal_u32`, `vpadalq_u32`: unsigned pairwise long add and accumulate wrappers. On `arm`, they delegate to private `priv_vpadal*` helpers defined outside this chunk. On `aarch64`/`arm64ec`, they compose `vpaddl*` plus `simd_add`.
- `vpadd_f16`, `vpadd_f32`, `vpadd_s8`, `vpadd_s16`, `vpadd_s32`, `vpadd_u8`, `vpadd_u16`, `vpadd_u32`: pairwise add wrappers. Floating and signed integer variants call LLVM `vpadd`/`faddp`/`addp` intrinsics directly, with duplicated little-endian and big-endian definitions. Unsigned integer variants reuse signed implementations through `transmute`.
- `vpaddl_s8`, `vpaddlq_s8`, `vpaddl_s16`, `vpaddlq_s16`, `vpaddl_s32`, `vpaddlq_s32`, and unsigned equivalents: pairwise add-long wrappers mapped to signed/unsigned LLVM `saddlp`/`uaddlp` or Arm `vpaddls`/`vpaddlu` intrinsics.
- `vpmax_*` and `vpmin_*` for `f32`, signed integer, and unsigned integer vector widths: pairwise max/min wrappers with direct LLVM intrinsic calls and endian-specific shuffle correction.
- `vqabs_s8`, `vqabsq_s8`, `vqabs_s16`, `vqabsq_s16`, `vqabs_s32`, `vqabsq_s32`: signed saturating absolute value, mapped to `sqabs`/`vqabs`.
- `vqadd_*` and `vqaddq_*` for signed and unsigned 8/16/32/64-bit vectors: saturating add wrappers implemented through `simd_saturating_add`.
- `vqdmlal_*` and `vqdmlsl_*`: widening saturating doubling multiply-accumulate/subtract-long wrappers. Lane and scalar variants validate const indices or duplicate scalars, then compose base `vqdmull*` results with `vqaddq_*` or `vqsubq_*`.
- `vqdmulh_*`, `vqdmulhq_*`, `vqdmull_*`: saturating doubling multiply-high and multiply-long wrappers. Base vector forms call LLVM `sqdmulh`/`sqdmull` intrinsics; lane and scalar forms extract or duplicate a scalar and call the base forms.
- `vqmovn_*`, `vqmovun_*`: saturating narrowing conversion wrappers, including signed-to-signed, unsigned-to-unsigned, and signed-to-unsigned variants mapped to `sqxtn`, `uqxtn`, and `sqxtun`.
- `vqneg_*`, `vqnegq_*`: signed saturating negate wrappers mapped to `sqneg`/`vqneg`.
- `vqrdmulh_*`, `vqrdmulhq_*`: rounding saturating doubling multiply-high wrappers and scalar/lane convenience forms. Base forms call LLVM `sqrdmulh`; wrappers duplicate lane/scalar operands.
- `vqrshl_*`, `vqrshlq_*`: signed and unsigned saturating rounding variable shift-left wrappers. Signed versions take signed shift-count vectors; unsigned versions take unsigned data and signed shift-count vectors.
- `vqrshrn_n_*`, `vqrshrun_n_*`: saturating rounding shift-right-and-narrow fixed-shift wrappers. Each exists in separate `target_arch = "arm"` and `not(target_arch = "arm")` definitions with different LLVM intrinsic signatures.
- `vqshl_n_*`, `vqshlq_n_*`: saturating fixed left-shift wrappers for signed and unsigned vectors. These validate shift immediates with `static_assert_uimm_bits!`, create signed shift-count vectors with `vdup*_s*`, then call variable-shift `vqshl*`.
- `vqshl_*`, `vqshlq_*`: variable saturating shift-left wrappers for signed and unsigned data. Base forms call LLVM `sqshl`/`uqshl` or Arm `vqshifts`/`vqshiftu`.
- `vqshlu_n_*`, `vqshluq_n_*`: signed saturating shift-left producing unsigned vectors. Arm and non-Arm definitions are separate; both pass a constant positive shift vector to LLVM `vqshiftsu`/`sqshlu`.
- `vqshrn_n_*`, `vqshrun_n_*`: non-rounding saturating shift-right-and-narrow fixed-shift wrappers, again split between Arm vector-shift-operand intrinsics and non-Arm immediate-operand intrinsics.
- `vqsub_*`, `vqsubq_*`: saturating subtract wrappers for signed and unsigned 8/16/32/64-bit vectors, implemented through `simd_saturating_sub`.
- `vraddhn_high_*`, `vraddhn_*`: rounding add returning high narrow. High-half forms compute low/narrow result via `vraddhn_*` and combine with an existing low half via `vcombine_*`; unsigned forms reuse signed `vraddhn_s*` with `transmute`.
- `vrecpe_f16`, `vrecpeq_f16`, `vrecpe_f32`, `vrecpeq_f32`: reciprocal-estimate wrappers for half and single precision floating vectors. The half-precision APIs require `neon,fp16` and exclude `arm64ec`.

## Control Flow and Implementation Patterns

Most functions are single-expression wrappers with no data-dependent branching. The meaningful control flow is compile-time selection through `#[cfg]` and `#[cfg_attr]`:

- Architecture split: many wrappers select `target_arch = "arm"` behavior separately from `aarch64`/`arm64ec` behavior. Arm often uses legacy LLVM Arm NEON intrinsic names and `target_feature(enable = "v7")`; AArch64 uses AArch64 intrinsic names and stable `neon_intrinsics` attributes.
- Endian split: `vpadd_*`, `vpmax_*`, and `vpmin_*` signed/floating/integer wrappers have separate little-endian and big-endian definitions. Little-endian variants call LLVM directly. Big-endian variants reverse vector lane order with `simd_shuffle!`, call the same LLVM intrinsic, then reverse the result back.
- Fixed shift split: `vqrshrn_n_*`, `vqrshrun_n_*`, `vqshlu_n_*`, `vqshrn_n_*`, and `vqshrun_n_*` have duplicate public names under mutually exclusive `cfg(target_arch = "arm")` and `cfg(not(target_arch = "arm"))`. Arm versions pass a vector of signed negative shift counts for right shifts or positive counts for left shifts; non-Arm versions generally pass immediate `i32` shift amounts where the AArch64 LLVM intrinsic expects one.
- Composition wrappers: several APIs are not direct intrinsics but are built from other public wrappers in this file. Examples include `vpadal_u*` on AArch64 (`simd_add(vpaddl_*(b), a)`), `vqdmlal_*` (`vqaddq_*` plus `vqdmull_*`), `vqdmlsl_*` (`vqsubq_*` plus `vqdmull_*`), scalar multiply wrappers (`vdup*` plus vector multiply), fixed left shifts (`vdup*` plus variable `vqshl*`), and high-narrow forms (`vraddhn_*` plus `vcombine_*`).

## State and Invariants

There is no runtime mutable state, allocation, I/O, or shared global state in this chunk. The persistent invariants are type-level and compile-time:

- Every public wrapper assumes the caller is executing with the declared target features, usually `#[target_feature(enable = "neon")]`, sometimes plus `fp16`, `v7`, or `v8`.
- Const generic lane/shift parameters are constrained with `static_assert_uimm_bits!` or range-based `static_assert!`. Lane widths are tied to vector shape: for example 2-bit lane indices for 4-lane 16-bit vectors, 1-bit for 2-lane 32-bit vectors, and 3-bit for 8-lane 16-bit vectors.
- Fixed right shifts validate `N >= 1` and an element-width-specific upper bound. The implementation represents right shifts as negative shift counts in Arm vector-count forms.
- The unsigned wrappers that use `transmute` rely on equal vector layout between signed and unsigned aliases with the same lane count and element width.
- Big-endian wrappers rely on symmetric lane reversal before and after LLVM calls to preserve the user-visible NEON lane order.

## Dependencies

Visible dependencies in this chunk include:

- Vector type aliases such as `int8x8_t`, `int16x8_t`, `int32x4_t`, `int64x2_t`, `uint8x16_t`, `float16x4_t`, and `float32x4_t`, defined elsewhere in the NEON module.
- LLVM intrinsic declarations inside `unsafe extern "unadjusted"` blocks, selected with `#[link_name = "..."]`.
- SIMD helper operations and macros: `simd_add`, `simd_saturating_add`, `simd_saturating_sub`, `simd_shuffle!`, `transmute`, `static_assert!`, and `static_assert_uimm_bits!`.
- Local NEON helpers defined elsewhere in this generated file: `priv_vpadal*`, `vpaddl*`, `vdup*`, `vdupq*`, `vdup_lane*`, `vdup_laneq*`, `vgetq_lane*`, `vcombine*`, `vqdmull*`, `vqdmulh*`, `vqrdmulh*`, `vqshl*`, `vqsub*`, and `vraddhn*`.
- Test-only `assert_instr` attributes that bind functions to expected assembly mnemonics such as `uadalp`, `addp`, `saddlp`, `uaddlp`, `fmaxp`, `smaxp`, `uminp`, `sqabs`, `sqadd`, `sqdmlal`, `sqdmulh`, `sqrdmulh`, `sqrshl`, `sqrshrn`, `uqshrn`, `sqshl`, `uqshl`, `sqshlu`, `sqsub`, `raddhn`, and `frecpe`.

## Risks and Edge Cases

- The chunk contains many duplicate public function names gated by mutually exclusive `cfg` attributes. Any incorrect cfg condition could create duplicate definitions or missing APIs for a target.
- Big-endian variants are manually lane-reordered. A wrong shuffle mask would compile and call the expected LLVM intrinsic but return lanes in the wrong order.
- Several unsigned APIs are implemented through signed APIs plus `transmute`. This is safe only if vector layout and operation semantics are bit-equivalent for the specific instruction family; semantic drift in the signed helper would affect unsigned wrappers.
- Fixed shift wrappers differ between Arm and non-Arm LLVM intrinsic signatures. The Arm versions pass constant vectors, while non-Arm versions often pass an immediate `i32`; changing one side without the other can create cross-target behavior mismatches.
- Const generic validation is critical for immediate-encoded instructions. Incorrect bounds could accept unencodable shifts/lanes or reject legal ones.
- Many wrappers are stable on non-Arm targets but unstable on `target_arch = "arm"`. Stability attributes are part of the public API contract and must remain aligned with upstream feature gates.
- Half-precision reciprocal and pairwise add wrappers exclude `arm64ec` despite having some `cfg_attr` references to `arm64ec` link names. The outer `#[cfg(not(target_arch = "arm64ec"))]` is part of the availability contract.
- Composition wrappers such as `vqdmlal_*` and `vqdmlsl_*` depend on the optimizer recognizing and lowering composed operations to the expected single instruction where `assert_instr` requires it.

## Unresolved Cross-Chunk References

- The chunk starts after code for signed `vpadal*` variants. The first visible statement belongs to the tail of a previous function, so the full signed add-accumulate-long context is in the prior chunk.
- `priv_vpadal_u8`, `priv_vpadalq_u8`, `priv_vpadal_u16`, `priv_vpadalq_u16`, `priv_vpadal_u32`, and `priv_vpadalq_u32` are referenced for `target_arch = "arm"` but not defined in this line range.
- Base helpers used by composition wrappers, including `vqdmull_*`, `vqsubq_*`, `vdup*`, `vgetq_lane*`, `vcombine*`, and `vraddhn_*`, are partially inside this chunk and partially outside it depending on function order.
- The reciprocal-estimate unsigned family begins after this chunk. Line 41931 is inside the documentation/attribute prelude for `vrecpe_u32`, so the API body and subsequent reciprocal-step/refinement functions must be handled by the next chunk.
- Module-level imports, vector type definitions, macro definitions, feature-gate setup, and any generator provenance are outside this chunk.

