# Chunk Research: chunk_6dd7d4ffbc5d_0005

Source path: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 27877-35056

## Scope

This chunk is a generated Rust `core_arch` NEON intrinsic wrapper slice. It starts inside the attribute block for `vmax_u32` and then contains a continuous run of public wrappers through the beginning of `vpadalq_s32`. The range is not syntactically independent: the first function's full metadata begins before line 27877, and the final function's aarch64/arm64ec branch continues after line 35056.

The visible code is mostly thin, inline, target-feature-gated wrappers around portable SIMD operations, lane-duplication helpers, widening/narrowing casts, LLVM intrinsic extern declarations, and a few architecture-specific private helper calls.

## APIs Defined

This chunk defines 321 `pub fn` NEON APIs. The visible families are:

- `vmax_u32` and `vmaxq_u32`: unsigned vector max for 2-lane and 4-lane `u32`, implemented with `simd_ge` plus `simd_select`.
- `vmaxnm_*`, `vmin_*`, and `vminnm_*`: floating max-number/min/min-number wrappers for `f16` and `f32`, plus integer min wrappers for signed and unsigned 8/16/32-bit lanes.
- `vmla*`, `vmlal*`, `vmls*`, and `vmlsl*`: multiply-accumulate and multiply-subtract families, including vector, scalar `_n`, lane, laneq, widening-long, and widening-long subtract variants.
- `vmmlaq_s32` and `vmmlaq_u32`: unstable i8 matrix multiply-accumulate wrappers requiring `neon,i8mm`, lowered through architecture-specific LLVM intrinsic names.
- `vmov_n_*` and `vmovq_n_*`: duplicate scalar-to-vector aliases that delegate to the corresponding `vdup_n_*` or `vdupq_n_*` helpers.
- `vmovl_*` and `vmovn_*`: widening and narrowing integer moves implemented with `simd_cast`.
- `vmul*` and `vmull*`: vector, scalar, lane, laneq, polynomial, and widening multiply wrappers.
- `vmvn*`, `vneg*`, `vorn*`, and `vorr*`: bitwise-not, arithmetic negate, OR-not, and OR wrappers.
- `vpadal_s8`, `vpadalq_s8`, `vpadal_s16`, `vpadalq_s16`, `vpadal_s32`, and the partial `vpadalq_s32`: signed pairwise add-and-accumulate long wrappers.

All functions expose Arm C intrinsic names as Rust functions over vector typedefs such as `uint32x4_t`, `float16x8_t`, `int16x4_t`, `poly8x16_t`, and related scalar types (`f16`, `f32`, `i16`, `u32`, etc.).

## Control Flow

Most functions are straight-line expression wrappers:

- Comparison/select wrappers compute a mask with `simd_ge` or `simd_le`, then select either input vector with `simd_select`.
- Arithmetic wrappers use `simd_add`, `simd_sub`, `simd_mul`, `simd_neg`, and `simd_cast` directly.
- Scalar `_n` wrappers first duplicate a scalar with `vdup_n_*` or `vdupq_n_*`, then call the vector form.
- Lane and laneq wrappers validate `LANE` with `static_assert_uimm_bits!`, duplicate the selected lane with `vdup_lane_*`, `vdup_laneq_*`, `vdupq_lane_*`, or `vdupq_laneq_*`, then call the vector form.
- Long accumulate/subtract wrappers compose widening multiply helpers such as `vmull_s16`, `vmull_u32`, or lane versions with `simd_add`/`simd_sub`.
- Some floating min/max-number, polynomial multiply, and i8 matrix multiply APIs declare an `unsafe extern "unadjusted"` function inside the wrapper and immediately call it.
- `vpadal*` wrappers branch at compile time: on `target_arch = "arm"` they call `priv_vpadal*` helpers; on `aarch64`/`arm64ec` they compute `simd_add(vpaddl*(b), a)`.

There is no runtime branching except through code produced by the compiler for the SIMD operations. The visible `#[cfg]` blocks are compile-time architecture selection.

## State And Side Effects

The wrappers do not mutate Rust-visible global state. Their only effects are returning SIMD vector values derived from their arguments.

Important state-like contracts are encoded in attributes:

- `#[target_feature(enable = "neon")]` is common, with additional `fp16`, `i8mm`, `v7`, `v8`, or `fp-armv8` gating where required.
- `#[cfg_attr(..., stable(...))]` and `#[unstable(...)]` expose stability state. Non-ARM targets generally have stable `neon_intrinsics` since `1.59.0`; fp16 functions use newer feature gates such as `stdarch_neon_fp16` or `stdarch_neon_f16`; i8mm matrix multiply remains unstable.
- `#[cfg(not(target_arch = "arm64ec"))]` excludes several fp16 APIs from arm64ec even though some link-name attributes mention arm64ec in shared patterns.
- Test-only `assert_instr` attributes encode expected instruction selection for ARM, AArch64, and arm64ec.

Arithmetic behavior follows the underlying SIMD operations. Integer multiply/add/subtract wrappers appear to use wrapping lane arithmetic as provided by Rust SIMD intrinsics. Floating wrappers inherit IEEE/LLVM behavior for the selected intrinsic, especially for `fmaxnm`/`fminnm` NaN handling.

## Dependencies

Visible code depends on definitions and helpers elsewhere in `generated.rs` or imported by the surrounding module:

- Vector aliases and scalar element types: `int8x8_t`, `int16x4_t`, `int32x4_t`, `int64x2_t`, `uint8x16_t`, `uint16x8_t`, `uint32x4_t`, `uint64x2_t`, `float16x4_t`, `float32x4_t`, `poly8x16_t`, `poly16x8_t`, `f16`, `p8`, and `p16`.
- Core SIMD intrinsics: `simd_ge`, `simd_le`, `simd_select`, `simd_add`, `simd_sub`, `simd_mul`, `simd_cast`, `simd_neg`, `simd_xor`, and `simd_or`.
- Lane and scalar duplication helpers: `vdup_n_*`, `vdupq_n_*`, `vdup_lane_*`, `vdup_laneq_*`, `vdupq_lane_*`, and `vdupq_laneq_*`.
- Widening and pairwise helpers reused compositionally: `vmull_*`, `vmull_lane*`, `vmull_laneq*`, `vpaddl_*`, and `vpaddlq_*`.
- ARM-only private helpers for pairwise add-accumulate long: `priv_vpadal_s8`, `priv_vpadalq_s8`, `priv_vpadal_s16`, `priv_vpadalq_s16`, `priv_vpadal_s32`, and `priv_vpadalq_s32`.
- Macros and attributes supplied by the stdarch build/test environment: `static_assert_uimm_bits!`, `assert_instr`, `rustc_legacy_const_generics`, `target_feature`, `cfg_attr`, `stable`, and `unstable`.
- LLVM intrinsic symbols referenced by `link_name`, including `llvm.arm.neon.vmaxnm.*`, `llvm.aarch64.neon.fmaxnm.*`, `llvm.arm.neon.vminnm.*`, `llvm.aarch64.neon.fminnm.*`, `llvm.aarch64.neon.pmull.v8i16`, `llvm.arm.neon.vmullp.v8i16`, `llvm.aarch64.neon.smmla.v4i32.v16i8`, and `llvm.aarch64.neon.ummla.v4i32.v16i8`.

## Risks And Invariants

- The chunk is generated code. Manual edits are risky because name, type, target-feature, stability, doc URL, and expected-instruction metadata must stay synchronized across many near-identical overloads.
- Lane wrappers rely on `static_assert_uimm_bits!` with widths matching source vector lane counts. A wrong width would either reject valid lanes or allow invalid lane immediates that cannot lower to the intended instruction.
- The wrappers often compose operations instead of calling a single target intrinsic. Instruction selection tests are therefore important; harmless-looking rewrites could regress codegen from a single NEON instruction to a longer sequence.
- `unsafe extern "unadjusted"` declarations must match LLVM intrinsic ABI, lane count, and element type exactly. A mismatched vector type or link name would be a compile-time or backend-lowering hazard.
- The fp16 APIs have extra architecture exclusions and feature gates. Removing `cfg(not(target_arch = "arm64ec"))` or changing `target_feature(enable = "neon,fp16")` would alter the public surface and may expose unsupported lowering.
- `vorn_u*`/`vornq_u*` use `transmute(c)` to construct an all-ones mask of the right unsigned vector shape before `simd_xor`. This depends on vector layout equivalence and on `c` being imported/defined as the local all-ones vector constant outside this chunk.
- `vpadal*` uses different lowering strategies for ARM and AArch64/arm64ec. The two branches must remain semantically equivalent even though one uses private helper intrinsics and the other composes `vpaddl*` with `simd_add`.
- The source range ends before `vpadalq_s32` is closed, so any parser or merger must combine the next chunk before compiling or reasoning about balanced braces.

## Unresolved Cross-Chunk References

- Lines before 27877 contain the missing leading attributes and documentation for `vmax_u32`.
- Definitions of vector types, imported SIMD intrinsics, `c` all-ones constants, macros, and private helper functions are outside this chunk.
- Many wrappers call helper APIs generated earlier or later in the same file, especially `vdup*`, `vmull*`, and `vpaddl*`.
- The full body and closing braces for `vpadalq_s32` continue after line 35056, and subsequent unsigned `vpadal*` APIs are likely in the next chunk.
- The generation source or template that created this repetitive wrapper sequence is not visible here; validating broad edits requires checking that generator and the stdarch NEON tests outside this range.
