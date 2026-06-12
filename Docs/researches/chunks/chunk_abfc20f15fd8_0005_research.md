# Chunk Research: chunk_abfc20f15fd8_0005

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/neon/generated.rs`  
Line range: 24654-31260

## Scope

This chunk is a generated AArch64 NEON intrinsic slice in Rust's `core_arch` implementation. It starts at the documentation and body for `vst1q_f32` and ends inside the big-endian implementation of `vzip2q_u16`; the preceding `vst1_f32` function ends immediately before this range, and the next `vzip2_u32` family starts immediately after it.

The visible APIs are public NEON intrinsics for stores, store-release lane stores, subtraction variants, table lookup and table-extension lookup, transpose/unzip/zip vector rearrangements, bit-test compares, signed saturating accumulate of unsigned values, and SHA3 `vxarq_u64`. Most functions are thin wrappers around Rust SIMD intrinsics, LLVM AArch64 intrinsics, atomic stores, or other NEON helpers.

## API Surface

The chunk exports stable or unstable `pub fn`/`pub unsafe fn` items with `#[target_feature]` gates and test-only expected-instruction attributes:

- `vst1*`, `vst1*_x2/_x3/_x4`, `vst1*_lane*`: single-register and multiple-register stores for `f32`, `f64`, signed/unsigned integer, and polynomial vectors. The simple `vst1*` functions use unaligned stores; `f64` multi-register variants call LLVM `st1xN` intrinsics; lane variants either extract and store a lane or call LLVM `stNlane` intrinsics.
- `vst2*`, `vst3*`, `vst4*`: interleaved stores for 2, 3, and 4 structures. Some scalar-width `f64` structures use `core::ptr::write_unaligned`, q-form `s64`/`f64` stores use `crate::core_arch::macros::interleaving_store!`, and unsigned/polynomial wrappers generally forward through signed versions with `transmute`.
- `vstl1*_lane_*`: unstable RCpc3 store-release lane intrinsics for 64-bit float, signed, unsigned, and polynomial lanes. These are gated by `#[target_feature(enable = "neon,rcpc3")]`, `#[cfg(target_has_atomic = "64")]`, and `stdarch_neon_feat_lrcpc3`.
- `vsub*`, `vsubl_high_*`, `vsubw_high_*`: subtract operations for scalar/vector `f64`, scalar `i64`/`u64`, unstable scalar `f16`, and high-half long/wide subtracts for signed and unsigned integer vectors.
- `vtbl*` and `vtbx*`: table lookup and extended table lookup for signed, unsigned, and polynomial 8-bit vector tables with 1-4 source registers.
- `vtrn1*`/`vtrn2*`: transpose vector halves for `f16`, `f32`, `f64`, integer, unsigned, and polynomial vector types.
- `vtst*` and `vtstd*`: bitwise test-bits-nonzero comparisons for 64-bit vector and scalar forms.
- `vuqadd*`: signed saturating accumulate of unsigned values for vector and scalar forms.
- `vuzp1*`/`vuzp2*`: unzip vector halves for the same broad type families as transpose.
- `vxarq_u64`: SHA3-gated exclusive-or-and-rotate with a 6-bit immediate.
- `vzip1*`/`vzip2*`: zip vector halves; this range includes all `vzip1` variants and the beginning of `vzip2`, ending at `vzip2q_u16`.

## Control Flow

The functions are mostly straight-line wrappers:

1. Public intrinsic functions validate compile-time immediates where relevant via `static_assert!` or `static_assert_uimm_bits!`.
2. The body either calls a Rust SIMD intrinsic/macro, calls an `unsafe extern "unadjusted"` LLVM intrinsic declared locally, forwards to another typed wrapper through `transmute`, or performs a raw/atomic store.
3. Endian-specific rearrangement functions are duplicated under `#[cfg(target_endian = "little")]` and `#[cfg(target_endian = "big")]`. Little-endian versions generally perform one direct `simd_shuffle!`; big-endian versions reverse both inputs, apply the logical shuffle, then reverse the return vector.
4. Test-only `#[cfg_attr(test, assert_instr(...))]` attributes encode expected AArch64 instruction selection but do not affect runtime behavior.

The only non-trivial data-dependent selection in this range appears in `vtbx*`: it uses `simd_select` to keep original destination lanes when table indices are outside the valid table size, while delegating in-range lanes to `vqtbx*` helpers. The rest of the chunk has no loops, allocation, dynamic dispatch, or persistent state.

## State And Safety

The chunk does not define long-lived state. State effects are caller-visible through stores and returned SIMD values:

- Store intrinsics mutate memory at caller-provided raw pointers. Safety depends on the pointer being valid for the number and type of elements stored, despite many bodies intentionally using unaligned writes or pointer casts.
- Lane store functions restrict `LANE` at compile time. Scalar single-lane forms require `LANE == 0`; q-form 64-bit lane operations accept one bit, and q-form 8-bit lane operations accept four bits.
- Store-release lane intrinsics cast `*mut i64` to `*mut crate::sync::atomic::AtomicI64`, extract a lane using `vget_lane_s64`/`vgetq_lane_s64`, and perform `Ordering::Release` stores. The pointer safety documentation references `core::ptr::write`, but the implementation additionally relies on valid atomic access to the destination.
- Arithmetic and rearrangement intrinsics are pure with respect to Rust memory, aside from any assumptions and UB boundaries inherited from `unsafe` SIMD operations and `transmute` calls.
- Several APIs are conditionally unstable or target-restricted: `f16` arithmetic/rearrangement uses FP16 gates and excludes `arm64ec`; SHA3 `vxarq_u64` requires `sha3`; `p64` store variants use `neon,aes`; RCpc3 store-release APIs require atomics and `rcpc3`.

## Dependencies

This chunk depends on surrounding module definitions outside the range:

- AArch64 NEON vector and aggregate tuple types such as `float64x2x4_t`, `int8x16x3_t`, `poly64x2_t`, `uint16x8_t`, and scalar polynomial types `p8`, `p16`, `p64`.
- SIMD helpers and macros: `simd_shuffle!`, `simd_extract!`, `simd_sub`, `simd_cast`, `simd_and`, `simd_ne`, `simd_lt`, `simd_select`, `transmute`, `static_assert!`, `static_assert_uimm_bits!`, and `crate::core_arch::macros::interleaving_store!`.
- NEON helper functions defined elsewhere in this file or module, including `vcombine_*`, `vget_high_*`, `vget_lane_*`, `vgetq_lane_*`, `vdup_n_*`, `vreinterpret_u8_s8`, `vqtbl*`, and `vqtbx*`.
- LLVM AArch64 intrinsics linked through local extern declarations, including `llvm.aarch64.neon.st1x*`, `llvm.aarch64.neon.st2lane.*`, `llvm.aarch64.neon.st3lane.*`, `llvm.aarch64.neon.st4lane.*`, `llvm.aarch64.neon.suqadd.*`, and `llvm.aarch64.crypto.xar`.
- Core and crate facilities: `crate::ptr::write_unaligned`, `core::ptr::write_unaligned`, `crate::mem::zeroed`, and `crate::sync::atomic::{AtomicI64, Ordering}`.

## Risks And Invariants

- These wrappers are ABI-level intrinsic definitions. Signature, target-feature, stability, and lane-const behavior must match Arm intrinsic expectations and Rust's published stdarch API.
- Pointer-casting store wrappers are intentionally low-level. Changing unaligned writes to aligned writes, or altering pointer element types, could introduce UB or change generated instructions.
- LLVM intrinsic declaration order is significant. Several store intrinsics pass vector registers first and the pointer last, matching LLVM intrinsic signatures rather than the public Rust argument order.
- Typed wrappers that forward via `transmute` rely on exact layout compatibility among signed, unsigned, and polynomial vector or pointer types. Any type layout change would affect many wrappers.
- Endian-specific shuffle masks are easy to regress. The big-endian reverse-shuffle-reverse pattern is an invariant for logical lane order parity with little-endian targets.
- `vtbx*` signed variants compare signed index vectors against positive limits after interpreting index bytes; unsigned and polynomial variants compare unsigned index vectors. This mirrors the local implementation pattern but should be checked carefully if refactored.
- Store-release intrinsics use `AtomicI64` even for `f64`, `u64`, and `p64` wrappers. This preserves the shared 64-bit release-store implementation but makes target atomic availability and pointer validity central correctness constraints.
- The chunk boundary splits both API families: it starts after `vst1_f32` and ends before the remaining `vzip2` variants, so family-level summaries require adjacent chunks.

## Unresolved Cross-Chunk References

- Previous chunk: contains `vst1_f32` and earlier `vst1` definitions, plus earlier helper/API families needed for a full generated-file ordering summary.
- Previous or earlier chunks: define or expose many helper functions used here, including `vget_high_*`, `vget_lane_*`, `vdup_n_*`, `vcombine_*`, `vqtbl*`, `vqtbx*`, and `vreinterpret_*`.
- Previous or module-level context: defines vector tuple structs and type aliases used throughout this range.
- Next chunk: continues immediately with `vzip2_u32`, the remaining `vzip2` integer/unsigned/polynomial variants, and later generated intrinsics.
- Whole-file merge should verify that all stable/unstable attributes, `target_feature` gates, and `assert_instr` expectations remain consistent across adjacent generated families, especially where this chunk only contains part of a family.
