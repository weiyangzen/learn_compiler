# Chunk Research: chunk_ea2e967a214b_0009

Source path: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 56084-62392

## Scope

This chunk covers a generated block of Arm shared NEON intrinsics. It begins in the tail of the `vshll_n_*` immediate shift-left-long family, then defines immediate right shift, right shift narrow, shift-left/shift-right insert, shift-right-and-accumulate, and a large set of `vst1`, `vst2`, and beginning `vst3` store intrinsics. The selected range starts just after preceding attributes for `vshll_n_s8` and ends in the middle of the non-Arm `vst3` family, immediately after documentation for `vst3q_s8`.

## APIs

The public APIs in this chunk are architecture-gated NEON functions with Rust vector aliases such as `int8x8_t`, `uint32x4_t`, `poly16x8_t`, `float16x8_t`, and aggregate register structs like `int8x8x3_t`.

Shift and insert APIs:

- `vshll_n_s8`, `vshll_n_u8`, `vshll_n_u16`, `vshll_n_u32`: widen and shift left by const immediate `N`.
- `vshr_n_*` and `vshrq_n_*` for signed and unsigned 8/16/32/64-bit lanes: shift right by const immediate `N`.
- `vshrn_n_*`: shift right narrow from wider vectors to narrower vectors.
- `vsli_n_*`, `vsliq_n_*`, `vsri_n_*`, `vsriq_n_*`: Arm-only immediate shift insert operations for signed, unsigned, and polynomial vectors.
- `vsra_n_*`, `vsraq_n_*`: signed or unsigned shift-right-and-accumulate operations.

Store APIs:

- `vst1_*` and `vst1q_*`: store one vector/register worth of lanes to memory.
- `vst1_*_x2`, `_x3`, `_x4` and `vst1q_*_x2`, `_x3`, `_x4`: store multiple single-element structures from 2, 3, or 4 vector registers.
- `vst1_lane_*` and `vst1q_lane_*`: store a single lane selected by const `LANE`.
- `vst2_*`, `vst2q_*`: store multiple 2-element structures from two registers.
- `vst2_lane_*`, `vst2q_lane_*`: store selected lanes from two-register structures.
- The chunk begins the `vst3_*`/`vst3q_*` family, including f16, f32, s8, s16, and s32 Arm definitions plus f32 and s8 non-Arm definitions before the chunk boundary.

Most functions are decorated with `#[inline]`, `#[target_feature(enable = "neon")]`, Arm-specific `v7`/`v8`/`fp16`/`aes` requirements where needed, `#[rustc_legacy_const_generics(...)]` for immediate or lane parameters, stability attributes split between non-Arm stable NEON and Arm unstable NEON, and test-only `assert_instr` expectations.

## Control Flow

The functions are intentionally shallow wrappers. There are no loops, long-lived branches, or local state machines. Runtime control flow is mostly:

- Compile-time immediate validation through `static_assert!` or `static_assert_uimm_bits!`.
- Direct calls to Rust SIMD primitives such as `simd_shl`, `simd_shr`, `simd_add`, `simd_cast`, and `simd_extract!`.
- Direct calls to helper intrinsics or generated helper wrappers such as `vshiftlins_v*i*`, `vshiftrins_v*i*`, `vst1_v*i*`, and `vst1q_v*i*`.
- Target-specific `unsafe extern "unadjusted"` LLVM intrinsic declarations followed by a single call.
- Simple wrapper delegation using `transmute` for unsigned and polynomial variants that share signed integer storage implementations.

Signed `vshr_n_*` uses a notable special case: when shifting by the full lane width, it clamps the actual SIMD shift count to width minus one, preserving arithmetic-shift behavior for all-one or all-zero sign extension. Unsigned `vshr_n_*` instead returns an all-zero vector via the relevant `vdup*_n_u*` when `N` equals the lane width, avoiding an oversized LLVM shift and matching logical shift semantics.

`vsra_n_*`/`vsraq_n_*` compose existing shift wrappers with `simd_add(a, shifted_b)`, so their semantic correctness depends on the `vshr_n_*`/`vshrq_n_*` edge-case handling in the same chunk.

For store families, Arm and non-Arm code paths often expose the same Rust API name but use separate `#[cfg(target_arch = "arm")]` and `#[cfg(not(target_arch = "arm"))]` definitions. The LLVM intrinsic argument order differs: Arm variants commonly pass pointer first and sometimes a lane-size immediate at the end, while AArch64-style variants commonly pass vector operands first and pointer last. Some non-Arm `vst2`/`vst3` integer/f32 stores use `crate::core_arch::macros::interleaving_store!` instead of a raw LLVM intrinsic declaration.

## State and Memory Effects

There is no persistent module state. The only side effects are memory writes performed by unsafe store intrinsics.

Pointer writes in this chunk include:

- Raw vector stores through LLVM NEON store intrinsics.
- Scalar lane stores through direct `*a = simd_extract!(...)`.
- 64-bit two-register `vst2_s64` stores through `core::ptr::write_unaligned(a.cast(), b)`, with `vst2_u64` and `vst2_p64` delegating to it through `transmute`.
- Interleaved `vst2`/`vst3` stores through `interleaving_store!`, which writes lanes in structure-interleaved order.

The safety docs in this range are minimal and generally say only that the intrinsic is unsafe. Callers must supply valid writable pointers for the number and type of elements stored, respect aliasing and initialization requirements, and call these functions only when the required target features are available.

## Dependencies

Visible intra-file and crate dependencies include:

- Vector type aliases and aggregate vector structs defined elsewhere in the NEON module.
- `static_assert!`, `static_assert_uimm_bits!`, and `simd_extract!` macros.
- SIMD operations: `simd_shl`, `simd_shr`, `simd_add`, `simd_cast`.
- Lane/vector constructors such as `vdup_n_s8`, `vdupq_n_s16`, `vdup_n_u8`, and their width/type variants.
- Arm-only shift-insert helpers: `vshiftlins_v8i8`, `vshiftlins_v16i8`, `vshiftlins_v4i16`, `vshiftlins_v8i16`, `vshiftlins_v2i32`, `vshiftlins_v4i32`, `vshiftlins_v1i64`, `vshiftlins_v2i64`, plus matching `vshiftrins_*` helpers.
- `transmute` for signed/unsigned/polynomial reinterpretation and pointer type adaptation.
- `crate::mem::align_of` for Arm `vst1` alignment constants.
- `core::ptr::write_unaligned` for compact 64-bit pair stores.
- `crate::core_arch::macros::interleaving_store!` for selected `vst2`/`vst3` implementations.
- LLVM intrinsic symbols such as `llvm.arm.neon.vst1*`, `llvm.arm.neon.vst2*`, `llvm.aarch64.neon.st1*`, `llvm.aarch64.neon.st2*`, and `llvm.aarch64.neon.st3*`.

## Risks

- The chunk has many nearly identical generated wrappers with target-specific duplicate names. A wrong `cfg`, stability attribute, link name, or argument order would compile only for some targets and could silently miscompile stores.
- Full-width shifts are handled manually. Signed and unsigned right shifts intentionally diverge; changing this logic could affect edge values like `N == 8`, `16`, `32`, or `64`.
- Store intrinsics are unsafe but have sparse safety docs. Invalid pointers, insufficient output space, or aliasing violations are entirely caller responsibility.
- `transmute` is used heavily to reuse signed implementations for unsigned and polynomial types. This relies on equal vector layout and element width across aliases.
- Several `assert_instr(nop)` cases show operations expected to lower to simple stores or scalar writes rather than the named NEON instruction in some configurations; tests must account for backend lowering differences.
- The f16 APIs are guarded by the newer unstable `stdarch_neon_f16` feature and exclude `arm64ec` in this range. Cross-target availability must be reconciled with surrounding chunks.
- The selected range ends mid-family, so a per-file merge must not infer the complete `vst3` API set from this chunk alone.

## Unresolved Cross-Chunk References

- The opening `vshll_n_s8` attributes and documentation begin before line 56084; preceding chunk context is needed for its full annotation block.
- Type definitions for all NEON vector aliases and aggregate `x2`/`x3`/`x4` structs are outside this chunk.
- The definitions or imports of `simd_*`, `static_assert*`, `simd_extract!`, `interleaving_store!`, and the `vshiftlins_*`/`vshiftrins_*` helpers are outside this line range.
- The full `vst3` non-Arm family continues after line 62392, beginning with the documented `vst3q_s8` item whose body is not included here.
- Later chunks are needed to confirm whether unsigned, polynomial, lane, and wider `vst3`/`vst4` wrappers continue the delegation patterns established here.
