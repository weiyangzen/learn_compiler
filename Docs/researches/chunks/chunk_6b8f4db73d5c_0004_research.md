# Chunk Research: chunk_6b8f4db73d5c_0004

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/neon/generated.rs`

Line range: 18276-24653

## Scope

This chunk is a generated portion of the AArch64 NEON intrinsic surface in `core_arch`. It starts in the middle of the saturating shift-right-narrow family and ends at the beginning of the `vst1_f32` store wrapper. The visible APIs are almost entirely `#[inline]` Rust wrappers for Arm intrinsics, with `#[target_feature]`, stability attributes, const-generic immediate checks, endian-specific overloads, and calls into LLVM intrinsics or shared SIMD helper macros.

The public API families covered here are:

- Saturating shift/narrow and subtract wrappers: `vqshr*`, `vqshrun*`, `vqsub*`.
- Table lookup and extended table lookup: private `vqtbl{1..4}`/`vqtbx{1..4}` LLVM bridges plus public signed, unsigned, and polynomial wrappers.
- Crypto and bit operations: `vrax1q_u64`, SHA512, SM3, SM4, `vrbit*`.
- Reciprocal and reciprocal-square-root estimates/steps/exponents: `vrec*`, `vrsqrt*`.
- Large reinterpret group between `f64`, `f16`, integer, polynomial, and `p128` vector types.
- Floating rounding families: `vrnd32*`, `vrnd64*`, `vrnd*`, `vrnda*`, `vrndi*`, `vrndm*`, `vrndn*`, `vrndp*`, `vrndx*`.
- Rounding shift/narrow, shift long/high, shift-left-insert, shift-right-insert: `vrsh*`, `vsh*`, `vsli*`, `vsri*`, scalar `vslid*`/`vsrid*`.
- FP8 scale, unsigned saturating add of signed values, square root, and first visible store wrappers.

## API Shape

Most functions are public intrinsic wrappers with a predictable structure: documentation links to Arm's intrinsic reference, `#[target_feature(enable = "...")]`, optional `#[cfg]`/`#[cfg_attr(test, assert_instr(...))]`, stability metadata, a small amount of validation or type conversion, and then either a direct LLVM intrinsic call or a call to another local wrapper.

The chunk uses several implementation styles:

- Direct LLVM bridges through `unsafe extern "unadjusted"` and `link_name`, for example scalar/vector saturating subtract, table lookup, reciprocal estimate, crypto, rounding-to-32/64, SM3/SM4, `vsli`, and `vsqadd`.
- Safe-looking public wrappers around unsafe internals, where immediates are constrained with `static_assert!` or `static_assert_uimm_bits!` before passing const generics to a lower-level intrinsic.
- Lane-scalar wrappers that duplicate a scalar into a vector, call a vector intrinsic, then extract lane 0, for example `vqshrnh_n_s16`, `vqsubb_s8`, and `vsqaddb_u8`.
- Type-family aliases implemented through `transmute`, especially unsigned and polynomial forms that reuse signed implementations, reinterpret casts, and scalar 64-bit wrappers around vector forms.
- Endian-specific overloads selected with `#[cfg(target_endian = "little")]` and `#[cfg(target_endian = "big")]`.
- Pure Rust SIMD helper calls such as `simd_bitreverse`, `simd_trunc`, `simd_round`, `simd_floor`, `simd_ceil`, `simd_round_ties_even`, `simd_fsqrt`, `simd_insert!`, and `simd_shuffle!`.
- Unsafe store wrappers at the end that use `crate::ptr::write_unaligned(ptr.cast(), a)`.

Several families are gated beyond baseline NEON:

- `sha3`: `vrax1q_u64` and SHA512 wrappers.
- `sm4`: SM3 and SM4 wrappers.
- `fp16`: half-precision vector and scalar operations, usually excluded on `target_arch = "arm64ec"`.
- `frintts`: 32-bit and 64-bit floating rounding operations, unstable under `stdarch_neon_ftts`.
- `fp8`: `vscale*`, unstable under `stdarch_neon_fp8`.
- `aes`: polynomial 64-bit shift insert wrappers.

## Control Flow

The control flow is shallow and generated. Most functions validate const-generic immediates, perform zero or more casts/shuffles, call one primitive, and return the result. There are no loops, no data-dependent branches, and no mutable global state in this chunk.

The more interesting flows are:

- High-half narrow wrappers combine an existing low vector `a` with a narrowed result from a wider vector `b`, for example `vqshrun_high_n_*`, `vrshrn_high_n_*`, `vshrn_high_n_*`, and `vrsubhn_high_*`.
- Scalar narrow wrappers duplicate the scalar input into a full vector, apply the vector narrow operation, and return lane 0. This relies on the vector intrinsic having lane-independent semantics.
- `vrshrd_n_*` implements rounding right shift by calling `vrshld_*` with a negative shift count, and `vrsrad_n_*` adds the rounded-shifted value to an accumulator with `wrapping_add`.
- Table lookup wrappers use private LLVM bridge functions over `int8x16_t` register tables. Public unsigned and polynomial forms transmute table vectors into signed byte vectors and transmute the result back.
- Extended table lookup `vqtbx*` has an accumulator argument; the LLVM primitive preserves accumulator bytes where indices are out of range.
- Big-endian variants reverse the relevant vectors with `simd_shuffle!` before invoking the little-endian-oriented primitive, then reverse the result. This pattern appears in `vqtbl*`, `vqtbx*`, `vsetq_lane_f64`, SHA512, SM3, and SM4 wrappers.
- `vsri_n_s*` uses `super::shift_right_and_insert!` for signed base implementations, while unsigned and polynomial variants transmute through those signed implementations.
- `vst1_f16`, `vst1q_f16`, and `vst1_f32` are unsafe pointer stores with no internal null, alignment, or bounds checks.

## State Model

There is no persistent software state. Inputs and outputs are scalar values, vector register values, immediates encoded as const generics, or raw destination pointers for stores.

Architectural state matters in a few places:

- `#[target_feature]` encodes required CPU features. Calling these functions is only valid under those feature assumptions.
- Floating-point rounding wrappers that use "current rounding mode" depend on the hardware FP environment or LLVM's corresponding nearbyint/frint semantics.
- Saturating operations depend on architectural saturation semantics, but this chunk does not expose or update an explicit QC flag state in Rust.
- Table lookup and crypto wrappers depend on lane order. Big-endian versions actively normalize lane order around LLVM intrinsics to preserve the public API's expected element ordering.
- Unsafe stores mutate memory through caller-provided pointers.

## Dependencies

This chunk depends on declarations and helpers outside the range:

- Vector, scalar, and aggregate NEON type aliases such as `int8x16_t`, `uint8x16x4_t`, `float16x8_t`, `poly64x2_t`, `p128`, and `f16`.
- Prior/later generated intrinsic wrappers such as `vqshrn_n_*`, `vqshrun_n_*`, `vqsub_*`, `vcombine_*`, `vdup_n_*`, `vdupq_n_*`, `vget_lane_*`, `vget_high_*`, `vshll_n_*`, `vshrn_n_*`, `vrshrn_n_*`, `vrsubhn_*`, `vshl_*`, and signed base implementations reused by unsigned/polynomial wrappers.
- Compile-time validation macros: `static_assert!`, `static_assert_uimm_bits!`, and `#[rustc_legacy_const_generics]`.
- Compiler and stdarch intrinsics/macros: `simd_shuffle!`, `simd_insert!`, `transmute`, `simd_bitreverse`, `simd_trunc`, `simd_round`, `simd_floor`, `simd_ceil`, `simd_round_ties_even`, `simd_fsqrt`, and `super::shift_right_and_insert!`.
- Helper scalar f16 functions: `roundf16`, `truncf16`, `floorf16`, `ceilf16`, `round_ties_even_f16`, and `sqrtf16`.
- LLVM intrinsic names under `llvm.aarch64.neon.*`, `llvm.aarch64.crypto.*`, `llvm.aarch64.frint*`, `llvm.nearbyint.*`, and `llvm.roundeven.*`.
- Test infrastructure that recognizes `assert_instr` attributes and architecture/environment cfgs.

## Risks and Anomalies

- The chunk begins after the start of a function family. The first visible lines complete a prior `vqshrnd_n_s64` wrapper before `vqshrnd_n_u64` begins at line 18286, so the full signed scalar narrow context is in the preceding chunk.
- The chunk ends at a doc line for the next store family after `vst1_f32`; complete store coverage is in the following chunk.
- Many functions are safe Rust APIs wrapping unsafe extern calls. Correctness relies on LLVM intrinsic ABI, `extern "unadjusted"` signatures, and exact vector type layout matching.
- Big-endian shuffling is repeated manually across large table, crypto, and lane-insert families. A wrong shuffle mask or missed operand would silently produce lane-order bugs on big-endian targets.
- `transmute` is pervasive. It is intentional for bit reinterpretation, but any type-size mismatch introduced elsewhere would become a compile-time or layout-sensitive failure.
- Const-generic immediate validation differs by family: some use `static_assert_uimm_bits!`, others explicit ranges such as `N >= 1 && N <= 64` or `N >= 0 && N <= 63`. These ranges are part of the public contract and must match Arm instruction encodings.
- Some `cfg_attr(test, assert_instr(...))` expectations differ by endian or target environment. For example high-half/narrow operations often assert `*2` instructions only on little-endian targets, and some tests exclude MSVC.
- Several half-precision scalar operations are unstable and excluded on `arm64ec`, while related vector reinterpret or vector math APIs may be stable under different feature names. Consumers and documentation need to preserve those feature distinctions.
- `vrndnh_f16` is documented in this chunk as "toward minus infinity" while its intrinsic name and `frintn`/`roundeven` implementation indicate nearest ties-to-even behavior. This looks like a generated documentation inconsistency.
- `vsqadd*` performs unsigned saturating accumulation of signed values. Signed operand transmutation or wrapper reuse must not accidentally change the mixed signed/unsigned semantics.
- `vst1_*` uses unaligned writes and is marked unsafe, but its safety docs are generic. Callers must still provide valid writable memory for the full vector width.

## Unresolved Cross-Chunk References

- The preceding chunk is needed to document the complete `vqshrnd_n_s64` implementation and the earlier saturating shift/narrow family that this chunk continues.
- The following chunk is needed to document the remainder of the `vst1*` store family and any matching load/store aggregate patterns.
- Definitions for helper macros, type aliases, `f16` helper functions, and many reused base intrinsics are outside this chunk and must be resolved by other reports before a whole-file dependency graph is complete.
- The generation source for `generated.rs` is not visible here. Any systematic issue, especially documentation text, endian shuffles, or repeated wrapper patterns, likely needs to be fixed in the generator rather than by editing this file directly.
