# Chunk Research: chunk_f64997a2d466_0008

Source path: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 49243-56083

## Scope

This chunk is a generated Rust `core_arch` NEON intrinsic block. It starts in the middle of the `vrev16q_u8` documentation/definition pair and ends in the middle of the `vshll_n_s8` definition. The visible code exports many `pub fn` wrappers for Arm NEON operations plus a small group of private ARM-only shift-insert helpers.

The covered intrinsic families are:

- Reverse/swap element order: `vrev16q_u8`, many `vrev32*`, many `vrev64*`, plus fp16 `vrev64_f16`/`vrev64q_f16`.
- Rounding arithmetic and shifts: `vrhadd*`, `vrshl*`, immediate `vrshr*_n_*`, `vrshrn_n_*`, `vrsra*_n_*`, and `vrsubhn*`.
- Reciprocal square-root estimates/steps: `vrsqrte*` and `vrsqrts*` for f16, f32, and u32 estimate forms.
- Lane insertion: `vset_lane_*` and `vsetq_lane_*` for float, signed, unsigned, and polynomial lane types.
- SHA/SHA256 crypto: `vsha1cq_u32`, `vsha1h_u32`, `vsha1mq_u32`, `vsha1pq_u32`, `vsha1su0q_u32`, `vsha1su1q_u32`, `vsha256h2q_u32`, `vsha256hq_u32`, `vsha256su0q_u32`, and `vsha256su1q_u32`.
- ARM-only private helpers: `vshiftlins_v*` and `vshiftrins_v*`.
- Shift-left operations: immediate `vshl_n_*`/`vshlq_n_*`, variable `vshl_*`/`vshlq_*`, and the first visible shift-left-long definitions `vshll_n_s16`, `vshll_n_s32`, and the start of `vshll_n_s8`.

## APIs And Attributes

Most visible items are public intrinsic wrappers with signatures over NEON vector aliases such as `int8x8_t`, `uint32x4_t`, `float32x4_t`, `poly16x8_t`, and scalar lane values (`i8`, `u32`, `f32`, `p64`, `f16`). Immediate forms use const generics, usually with `#[rustc_legacy_const_generics(...)]` to preserve the legacy intrinsic call syntax.

Common attributes and gates in this chunk:

- `#[inline]` on all visible wrappers.
- `#[target_feature(enable = "neon")]` for ordinary NEON operations.
- `#[cfg_attr(target_arch = "arm", target_feature(enable = "v7"))]` for ARMv7 NEON wrappers.
- `#[cfg_attr(target_arch = "arm", target_feature(enable = "v8"))]` on fp16 and crypto forms that need newer ARM features.
- `#[target_feature(enable = "neon,fp16")]` for fp16 vector operations, commonly also `#[cfg(not(target_arch = "arm64ec"))]`.
- `#[target_feature(enable = "sha2")]` for SHA/SHA256 crypto intrinsics.
- `#[target_feature(enable = "neon,aes")]` on some polynomial 64-bit lane insertion forms.
- Stability split: non-ARM targets are mostly `stable(feature = "neon_intrinsics", since = "1.59.0")`, crypto wrappers use `stable(feature = "aarch64_neon_crypto_intrinsics", since = "1.72.0")`, fp16 estimate/step wrappers use `stable(feature = "stdarch_neon_fp16", since = "1.94.0")`, and ARM wrappers are generally `unstable(feature = "stdarch_arm_neon_intrinsics", issue = "111800")`.
- Test-only `assert_instr(...)` attributes encode expected instruction lowering, with ARM mnemonics such as `vrev32.8`, `vrhadd`, `vrsqrte`, `vshl`, and AArch64 mnemonics such as `rev32`, `urhadd`, `frsqrte`, `sshl`, `ushl`, `sha1c`, and `sha256h`.

The same Rust intrinsic name is often defined twice under mutually exclusive `#[cfg(target_endian = "little")]` and `#[cfg(target_endian = "big")]`, so there are duplicate-looking signatures that are not simultaneously compiled.

## Implementation Patterns

Reverse intrinsics are implemented with `simd_shuffle!`. Little-endian definitions directly express the architectural lane permutation. Big-endian definitions usually reverse the whole vector first, apply the little-endian logical permutation, then reverse the result back. This pattern appears throughout `vrev16q_u8`, `vrev32*`, `vrev64*`, and fp16 reverse functions.

Lane insertion wrappers use `static_assert_uimm_bits!(LANE, bits)` to constrain the const lane index, then call `simd_insert!`. Big-endian versions shuffle the vector before and after insertion to preserve Arm's lane numbering semantics. Lane bit widths are type-dependent: 1 bit for two-lane 64-bit vectors, 2 bits for four-lane vectors, 3 bits for eight-lane vectors, and 4 bits for sixteen-lane byte vectors.

Immediate shift wrappers validate `N` at compile time. `vshl_n_*` uses `static_assert_uimm_bits!` and lowers to `simd_shl(a, vdup*_n_*(N as _))`. `vrshr*_n_*` validates `1..=lane_width` and delegates to variable rounding shifts by duplicating `-N` into the signed shift-count vector. `vrsra*_n_*` validates the same range and computes `simd_add(a, vrshr*_n_*(b))`.

Narrowing and high-half operations mix direct LLVM intrinsic calls with type reinterpretation. Signed `vrshrn_n_s*` has separate ARM and non-ARM definitions: ARM passes a vector of negative shift counts to `llvm.arm.neon.vrshiftn.*`, while non-ARM passes an immediate `i32` to `llvm.aarch64.neon.rshrn.*`. Unsigned `vrshrn_n_u*` wrappers transmute through the signed versions. Signed `vrsubhn_s*` calls LLVM intrinsics directly, while unsigned `vrsubhn_u*` transmutes through signed wrappers.

Floating reciprocal square-root estimate/step wrappers are thin `unsafe extern "unadjusted"` calls into target-specific LLVM intrinsics. The f16 forms require `neon,fp16` and exclude `arm64ec`; f32 and u32 forms require ordinary NEON.

SHA and SHA256 wrappers call target-specific LLVM crypto intrinsics. Little-endian versions pass vector arguments directly. Big-endian versions shuffle `uint32x4_t` inputs with `[3, 2, 1, 0]`, call the intrinsic, then shuffle the result back. `vsha1h_u32` is scalar and has no endian-specific duplicate.

The private ARM-only `vshiftlins_v*` and `vshiftrins_v*` helpers wrap `llvm.arm.neon.vshiftins.*`, passing a vector constant of `N` for left insert or `-N` for right insert. They are not public APIs but can be used by other generated wrappers in nearby chunks.

## Control Flow

There is no complex branching or runtime state machine. Runtime flow in each wrapper is direct:

1. Compile-time cfg attributes select the target architecture, endian variant, stability, and feature gates.
2. Const generic immediates are checked using `static_assert!` or `static_assert_uimm_bits!`.
3. The wrapper either performs a local SIMD operation (`simd_shuffle!`, `simd_insert!`, `simd_shl`, `simd_add`, `simd_cast`, `transmute`) or declares a small target-specific `unsafe extern "unadjusted"` LLVM intrinsic and calls it.
4. Big-endian variants add pre/post lane shuffles around the same logical operation.

Several public wrappers depend on earlier public wrappers in this same chunk: for example, `vrsra*_n_*` calls `vrshr*_n_*`, and unsigned `vrshrn_n_u*` calls signed `vrshrn_n_s*` through `transmute`.

## State And Data

The chunk introduces no mutable global state and no persistent data structures. The only local state is temporary vector values such as `a`, `b`, `ret_val`, and endian-normalized arguments. Immediate constants are encoded through const generics and constant vector constructors such as `int16x8_t([-N as i16; 8])`.

Semantic state is mostly compile-time:

- Target architecture and endian cfgs determine which definition of a duplicated intrinsic exists.
- Target features determine whether callers may invoke a wrapper safely.
- Const generic bounds define valid lanes and shift distances.
- LLVM `link_name` attributes define the backend intrinsic contract that these wrappers rely on.

## Dependencies

Visible dependencies include:

- Vector/scalar aliases such as `int8x8_t`, `uint64x2_t`, `float16x8_t`, `poly64x2_t`, `f16`, `p8`, `p16`, and `p64`, defined outside this chunk.
- SIMD compiler intrinsics/macros: `simd_shuffle!`, `simd_insert!`, `simd_shl`, `simd_add`, `simd_cast`, and `transmute`.
- Immediate validation macros: `static_assert!` and `static_assert_uimm_bits!`.
- Duplication helpers used as shift-count vector constructors: `vdup_n_*` and `vdupq_n_*`.
- LLVM NEON intrinsic symbols selected by `link_name`, including `llvm.arm.neon.*`, `llvm.aarch64.neon.*`, and `llvm.aarch64.crypto.*`.
- Architecture cfgs for `target_arch = "arm"`, `aarch64`, and `arm64ec`, plus `target_endian`.
- Test infrastructure for `assert_instr`.

Cross-wrapper dependencies visible in the chunk include:

- `vrshr*_n_*` depends on `vrshl*`/`vrshlq*` and `vdup*_n_*`.
- `vrsra*_n_*` depends on `vrshr*_n_*` and `simd_add`.
- Unsigned `vrshrn_n_u*` depends on signed `vrshrn_n_s*`.
- Unsigned `vrsubhn_u*` depends on signed `vrsubhn_s*`.
- `vshll_n_s16` and `vshll_n_s32` depend on `simd_cast`, `simd_shl`, and widened `vdupq_n_s*` helpers.

## Risks And Edge Cases

- The range starts after the first doc line for `vrev16q_u8`; a chunk-local parser will see an incomplete attribute block at the top.
- The range ends inside `vshll_n_s8`; line 56083 contains `static_assert!(N >= 0 && N <= 8);`, but the return expression and closing brace are outside this chunk.
- Duplicate public function names are intentional because of mutually exclusive cfgs. Removing or changing an endian cfg would create duplicate definitions or silently drop one endian implementation.
- Big-endian support relies on exact shuffle masks. A single lane-index error would preserve type correctness but change architectural semantics.
- Many wrappers are thin `unsafe extern "unadjusted"` calls. Type signatures and `link_name` strings must exactly match LLVM's expected intrinsic ABI.
- Const generic ranges are part of the API contract. Immediate shifts use different bounds from lane insertion, and narrowing shifts have narrower legal ranges than full-width shifts.
- Unsigned narrow/high-half wrappers reuse signed implementations with `transmute`; this is compact but depends on equal vector layouts and bitwise-equivalent instruction semantics.
- fp16 and crypto wrappers have stricter feature gates and stability histories. Accidentally broadening them could expose unsupported instructions on ARM, AArch64, or `arm64ec`.
- The generated doc strings for some SHA256 functions say "SHA1 schedule update" even when the linked intrinsic is SHA256. This appears to be generated documentation inconsistency rather than control-flow behavior, but it can mislead readers.

## Unresolved Cross-Chunk References

- The immediately preceding lines contain the start of the `vrev16q_u8` item whose doc attributes are already in progress at line 49243.
- The body and closing brace of `vshll_n_s8` continue after line 56083, and unsigned/remaining shift-left-long wrappers likely follow in the next chunk.
- Definitions of vector aliases, polynomial scalar aliases, `f16`, SIMD macros, assertion macros, and `vdup*_n_*` helpers are outside this chunk.
- The generator that emitted this large `generated.rs` file is outside this chunk, so the source of repeated patterns and doc text cannot be verified here.
- Test modules or compiletest harnesses that interpret `assert_instr` are outside this chunk.
- Public consumers of these intrinsics are external callers; this chunk only defines the wrappers and does not show higher-level algorithms using them.
