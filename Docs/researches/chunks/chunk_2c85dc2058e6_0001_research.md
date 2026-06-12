# Chunk Research: chunk_2c85dc2058e6_0001

Source: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 1-7355

## Scope

This chunk is the beginning of an automatically generated Rust stdarch source file for shared ARM/AArch64 NEON and related intrinsics. The header states that edits should be made in `crates/stdarch-gen-arm/spec/` and regenerated with `cargo run --bin=stdarch-gen-arm -- crates/stdarch-gen-arm/spec`.

The chunk contains:

- CRC32 intrinsic wrappers.
- ARM-only private `vpadal` helper shims.
- Public NEON arithmetic, absolute difference, absolute value, bitwise, AES, compare, and count-leading-sign-bit APIs through the start of `vcltz_f16`.
- The last visible line is the `pub fn vcltz_f16(a: float16x4_t) -> uint16x4_t {` signature; its implementation is outside this chunk.

## API Groups

### CRC32 wrappers, lines 16-202

Public functions:

- `__crc32b`, `__crc32h`, `__crc32w`: CRC32 over 8/16/32-bit input.
- `__crc32cb`, `__crc32ch`, `__crc32cw`: CRC32-C over 8/16/32-bit input.
- `__crc32d`, `__crc32cd`: ARM-only 64-bit forms implemented as two 32-bit LLVM CRC calls.

These wrappers use `#[target_feature(enable = "crc")]`, add `#[target_feature(enable = "v8")]` on ARM, and link to `llvm.aarch64.crc32*` or `llvm.arm.crc32*` via local `unsafe extern "unadjusted"` declarations. The 64-bit ARM-only functions split `u64` into low and high `u32` words and feed them sequentially to the 32-bit CRC intrinsic.

### Private ARM `vpadal` helpers, lines 204-421

Private functions:

- Signed: `priv_vpadal_s8`, `priv_vpadalq_s8`, `priv_vpadal_s16`, `priv_vpadalq_s16`, `priv_vpadal_s32`, `priv_vpadalq_s32`.
- Unsigned: `priv_vpadal_u8`, `priv_vpadalq_u8`, `priv_vpadal_u16`, `priv_vpadalq_u16`, `priv_vpadal_u32`, `priv_vpadalq_u32`.

These are `#[cfg(target_arch = "arm")]` only, require NEON and ARM v7, and wrap `llvm.arm.neon.vpadals.*` / `llvm.arm.neon.vpadalu.*` symbols. They are private helper APIs, likely consumed by later public pairwise add-and-accumulate intrinsics outside this chunk.

### Absolute difference and accumulation, lines 423-829

Public APIs include:

- `vaba_*` and `vabaq_*` for signed/unsigned 8/16/32-bit vectors.
- `vabal_*` for signed/unsigned long accumulation.
- `vabd_*`, `vabdq_*`, and `vabdl_*` families for floating, signed integer, and unsigned integer absolute differences.

Control flow is mostly compositional:

- `vaba*` computes `simd_add(a, vabd*(b, c))`.
- `vabal_s*` computes a signed absolute difference, casts through the corresponding unsigned vector width, widens, then adds to the accumulator.
- `vabal_u*` casts the unsigned absolute difference to a wider vector and adds.
- `vabd_f16`, `vabdq_f16`, `vabd_f32`, and `vabdq_f32` call LLVM float absolute-difference intrinsics.
- Integer `vabd*` wrappers call `llvm.aarch64.neon.sabd/uabd.*` or `llvm.arm.neon.vabds/vabdu.*`.
- `vabdl_s*` composes `vabd_s*`, unsigned casts, and widening casts; `vabdl_u*` casts `vabd_u*` directly.

### Absolute value and add families, lines 1432-3166

Absolute value APIs:

- `vabs_f16`, `vabsq_f16`, `vabs_f32`, `vabsq_f32` use `simd_fabs`.
- `vabs_s8`, `vabsq_s8`, `vabs_s16`, `vabsq_s16`, `vabs_s32`, `vabsq_s32` implement wrapping absolute value using `simd_neg`, `simd_ge`, and `simd_select`.
- `vabsh_f16` is a scalar `f16` wrapper implemented by duplicating into a vector, calling `vabs_f16`, and extracting lane 0.

Add APIs:

- `vadd_f16`, `vaddq_f16`, `vadd_f32`, integer `vadd_*`, and `vaddq_*` use `simd_add`.
- Polynomial `vadd_p8`, `vaddq_p8`, `vadd_p16`, `vaddq_p16`, `vadd_p64`, `vaddq_p64`, and `vaddq_p128` implement bitwise XOR semantics, not arithmetic addition.
- `vaddh_f16` uses scalar `a + b`.
- `vaddhn_*` and `vaddhn_high_*` add wide operands, shift right by half the source element width, narrow by cast, and optionally combine with a retained low vector using `vcombine_*`.
- `vaddl_*` widens both operands using `simd_cast` and adds.
- `vaddl_high_*` first extracts high lanes with `vget_high_*`, then widens and adds.
- `vaddw_*` widens the smaller operand and adds to a wider accumulator.
- `vaddw_high_*` extracts high lanes from the smaller operand, widens, and adds.

### AES crypto wrappers, lines 3168-3435

Public APIs:

- `vaesdq_u8`
- `vaeseq_u8`
- `vaesimcq_u8`
- `vaesmcq_u8`

Each API has little-endian and big-endian definitions behind mutually exclusive `#[cfg(target_endian = "...")]` gates. Little-endian forms directly call LLVM crypto intrinsics. Big-endian forms reverse byte order with `simd_shuffle!` before the LLVM call and reverse the result afterward. These require `#[target_feature(enable = "aes")]`; ARM additionally requires v8.

### Bitwise operations, lines 3437-4775

Public APIs:

- `vand*`: signed/unsigned 8/16/32/64 and 128-bit `q` variants, implemented with `simd_and`.
- `vbic*`: signed/unsigned 8/16/32/64 and `q` variants, implemented as `a & !b` using all-ones splats, `simd_xor`, and `simd_and`; unsigned variants use `transmute` for all-ones masks.
- `vbsl*`: select between `b` and `c` under mask `a`, implemented as `(a & b) | (!a & c)` with `simd_and`, `simd_xor`, `simd_or`, and `transmute`.

The `vbsl` group covers float, poly, signed, and unsigned vector shapes. Float16 variants are excluded on `arm64ec`.

### Floating absolute comparisons, lines 4777-5165

Public APIs:

- `vcage_f16`, `vcageq_f16`, `vcage_f32`, `vcageq_f32`: absolute compare greater-than-or-equal; direct LLVM calls.
- `vcagt_f16`, `vcagtq_f16`, `vcagt_f32`, `vcagtq_f32`: absolute compare greater-than; direct LLVM calls.
- `vcale_*` and `vcaleq_*`: absolute compare less-than-or-equal by swapping operands and calling `vcage*`.
- `vcalt_*` and `vcaltq_*`: absolute compare less-than by swapping operands and calling `vcagt*`.

Half-precision APIs require `neon,fp16`, are stable for non-ARM where noted, and are excluded on `arm64ec`.

### Equality comparisons, lines 5185-5545

Public APIs:

- Float: `vceq_f16`, `vceqq_f16`, `vceq_f32`, `vceqq_f32`.
- Signed integer: `vceq_s8`, `vceqq_s8`, `vceq_s16`, `vceqq_s16`, `vceq_s32`, `vceqq_s32`.
- Unsigned integer: `vceq_u8`, `vceqq_u8`, `vceq_u16`, `vceqq_u16`, `vceq_u32`, `vceqq_u32`.
- Polynomial 8-bit: `vceq_p8`, `vceqq_p8`.

All visible implementations use `simd_eq` and return unsigned mask vector types matching lane width.

### Greater-than and greater-or-equal comparisons, lines 5565-6312

Public APIs:

- `vcge_*` / `vcgeq_*` for float, signed integer, and unsigned integer vectors use `simd_ge`.
- `vcgez_f16` / `vcgezq_f16` compare half-precision vectors against explicit zero vectors built with `f16x4::new` / `f16x8::new`.
- `vcgt_*` / `vcgtq_*` for float, signed integer, and unsigned integer vectors use `simd_gt`.
- `vcgtz_f16` / `vcgtzq_f16` compare half-precision vectors against zero using `simd_gt`.

The test annotations map unsigned greater-or-equal to AArch64 `cmhs`, unsigned greater-than to `cmhi`, and signed/float forms to the expected signed/float compare mnemonics.

### Less-than and less-or-equal comparisons, lines 6333-7355

Public APIs in the fully visible part:

- `vcle_*` / `vcleq_*` for float, signed integer, and unsigned integer vectors use `simd_le`.
- `vclez_f16` / `vclezq_f16` compare half-precision vectors against explicit zero vectors using `simd_le`.
- `vclt_*` / `vcltq_*` for float, signed integer, and unsigned integer vectors use `simd_lt`.

The chunk ends at the signature for `vcltz_f16(a: float16x4_t) -> uint16x4_t`; its body and any following `vcltz*` variants are unresolved in the next chunk.

### Count leading sign bits, lines 6716-7015

Public APIs:

- Signed direct LLVM wrappers: `vcls_s8`, `vclsq_s8`, `vcls_s16`, `vclsq_s16`, `vcls_s32`, `vclsq_s32`.
- Unsigned wrappers: `vcls_u8`, `vclsq_u8`, `vcls_u16`, `vclsq_u16`, `vcls_u32`, `vclsq_u32`.

Signed variants call `llvm.arm.neon.vcls.*` or `llvm.aarch64.neon.cls.*`. Unsigned variants transmute to the corresponding signed vector and call the signed function, returning a signed vector count type.

## Control Flow Patterns

Most functions are leaf wrappers with no branching except compile-time `cfg` selection. Runtime control flow is limited to straight-line SIMD expressions:

- Direct LLVM shim call through local `unsafe extern "unadjusted"` declaration.
- Composition of previously defined NEON wrappers such as `vaba* -> vabd*`, `vabdl* -> vabd*`, `vcale* -> vcage*`, `vcalt* -> vcagt*`, and unsigned `vcls* -> signed vcls*`.
- Generic SIMD intrinsic use: `simd_add`, `simd_sub`-like operations via add/neg, `simd_cast`, `simd_and`, `simd_or`, `simd_xor`, `simd_eq`, `simd_ge`, `simd_gt`, `simd_le`, `simd_lt`, `simd_select`, `simd_fabs`, `simd_neg`, `simd_shr`, and `simd_shuffle!`.
- Lane/high-half composition with `vget_high_*`, `vcombine_*`, `vdup_n_f16`, and `vget_lane_f16`.

No mutable global state, heap allocation, loops, panics, or runtime feature detection are visible in this chunk.

## State and Type Invariants

- All APIs operate entirely on input vector/scalar values and return computed values.
- Mask-returning compare functions use unsigned vector return types with matching lane width.
- Many widening/narrowing functions rely on lane-count and element-width correspondence enforced by concrete vector types.
- `vaddhn*` narrows the high half of each lane sum by shifting before casting.
- `vbsl*` and `vbic*` depend on all-ones masks produced through signed splats and, for unsigned/poly/float forms, bit-preserving `transmute`.
- Half-precision vector APIs depend on `f16`, `f16x4`, `f16x8`, `float16x4_t`, and `float16x8_t` definitions imported from `super::*`.
- ARM/AArch64 symbol names differ behind `cfg_attr`; the Rust signature stays consistent across targets where the API is enabled.

## Dependencies

Local/imported dependencies visible through `use super::*`:

- NEON vector type aliases such as `int8x8_t`, `uint16x8_t`, `float32x4_t`, `poly8x16_t`, `p128`, and many others.
- Vector tuple/aggregate helpers used indirectly or later in the generated file are not defined here.
- SIMD helpers/macros and intrinsics such as `simd_add`, `simd_cast`, `simd_eq`, `simd_ge`, `simd_gt`, `simd_le`, `simd_lt`, `simd_select`, `simd_shuffle!`, `transmute`, `vcombine_*`, `vget_high_*`, `vdup_n_f16`, and `vget_lane_f16`.

External/compiler dependencies:

- LLVM intrinsic symbols declared in local unsafe extern blocks, including CRC, NEON absolute-difference, AES, floating absolute compare, and CLS symbols.
- Rust target feature gates: `crc`, `neon`, `fp16`, `aes`, plus ARM-specific `v7`/`v8`.
- Architecture cfgs: `target_arch = "arm"`, `aarch64`, `arm64ec`.
- Endianness cfgs for AES and some instruction assertion attributes.
- Stability/feature attributes: `neon_intrinsics`, `stdarch_neon_fp16`, `stdarch_neon_f16`, `stdarch_aarch64_crc32`, `stdarch_aarch32_crc32`, `stdarch_arm_neon_intrinsics`, and `aarch64_neon_crypto_intrinsics`.
- Test-only dependency on `stdarch_test::assert_instr`.

## Risks and Edge Cases

- This file is generated; manual edits would be overwritten and may diverge from the spec generator.
- `unsafe extern "unadjusted"` link names must exactly match LLVM backend intrinsics for every architecture and vector shape. A typo or unsupported LLVM intrinsic causes compile/link/codegen failures.
- Several public Rust names are intentionally duplicated under mutually exclusive cfgs, especially AES little-endian and big-endian versions. If cfg predicates are changed incorrectly, duplicate definitions or missing APIs can result.
- Big-endian AES byte reversal is subtle: inputs and outputs are reversed around the LLVM call. Any mismatch would produce target-endian-only crypto bugs.
- Signed absolute-value functions are explicitly wrapping. Minimum signed lane values remain negative after absolute value; this matches wrapping semantics but is a behavioral trap for consumers expecting saturation.
- Polynomial `vadd_p*` APIs implement XOR. The doc string says bitwise exclusive OR, but the function name resembles addition, so callers and reviewers must preserve polynomial semantics.
- `vbic*` and `vbsl*` rely on bitwise transmute between signed, unsigned, float, and polynomial vector representations. These casts are intentional but sensitive to vector layout/type changes.
- `vaddhn*` depends on right shifts by exact half-width constants (`8`, `16`, `32`) before narrowing; signed right shift semantics and wrapping add behavior must remain consistent with target instruction expectations.
- Half-precision APIs are excluded on `arm64ec` in this chunk for several groups. Cross-target availability must be checked when moving or reusing these wrappers.
- Compare wrappers return all-lanes mask vectors rather than booleans; downstream code must preserve mask typing and all-bits-set semantics.

## Unresolved Cross-Chunk References

- The implementation of `vcltz_f16` starts at line 7355 and continues outside this chunk. Its body, zero-vector construction, and any related `vcltzq_*` or integer `vcltz*` variants must be checked in the next chunk.
- Many helper functions/types used here are imported from `super::*` and are not defined in this chunk: vector aliases, `vcombine_*`, `vget_high_*`, lane extraction/duplication helpers, and SIMD primitive wrappers/macros.
- Private `priv_vpadal_*` helpers are defined here but not used in this visible range; likely public consumers appear later in the generated file.
- The chunk references generator inputs under `crates/stdarch-gen-arm/spec/`, but the generation rules and spec entries are outside this source chunk.
- Test expectations via `assert_instr` are visible, but actual tests or macro behavior live outside this chunk.
