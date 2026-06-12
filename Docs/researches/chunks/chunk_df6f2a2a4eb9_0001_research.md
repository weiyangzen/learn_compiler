# Chunk Research: chunk_df6f2a2a4eb9_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512dq.rs`
Line range: 1-5437

## Scope

This chunk is the opening 5,437-line slice of Rust's `core_arch` AVX-512DQ x86 intrinsic wrapper module. It begins with imports from `crate::core_arch::{simd::*, x86::*}`, `crate::intrinsics::simd::*`, and `mem::transmute`, then defines public wrappers for AVX-512DQ and AVX-512DQ+VL intrinsics through the start of the single-precision `Range` family.

The visible code defines 329 public functions before the chunk boundary. Most wrappers are pure vector or mask transformations over `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, `__m512`, `__m512d`, `__m512i`, `__mmask8`, and `__mmask16`. Five public functions are `const unsafe fn` because they dereference caller-provided pointers for mask test/load/store helpers. The chunk ends at line 5437 on the signature of `_mm_range_ps`; that function body and the rest of the range/fp-class/test module content are outside this requested range.

## APIs Defined

Major API families in this chunk:

- Bitwise floating-point logic: masked and zero-masked `and`, `andnot`, `or`, and `xor` variants for packed `pd` and `ps` lanes. Full 512-bit forms implement raw bit logic through integer SIMD vectors (`u64x8` or `u32x16`) and narrower masked forms often delegate to existing SSE/AVX helpers before applying AVX-512 masks.
- Broadcasts: `broadcast_f32x2`, `broadcast_f32x8`, `broadcast_f64x2`, `broadcast_i32x2`, `broadcast_i32x8`, `broadcast_i64x2`, with unmasked, writemask, and zeromask variants for the supported destination widths.
- Extract operations: lane-block extraction for `f32x8`, `f64x2`, `i32x8`, and `i64x2`, selected by `IMM8` and guarded by `static_assert_uimm_bits!`. Masked variants preserve `src` lanes or zero inactive lanes.
- Insert operations: lane-block insertion for the same float and integer block sizes. Implementations use casts plus `simd_shuffle!`, with `IMM8` selecting the destination block.
- Conversions: signed and unsigned 64-bit integer to floating-point conversions, floating-point to signed and unsigned 64-bit integer conversions, and truncating floating-point to integer conversions. These include 128-, 256-, and 512-bit forms where AVX-512VL is required for narrow vectors.
- 64-bit integer multiply: `_mm_mullo_epi64`, `_mm256_mullo_epi64`, `_mm512_mullo_epi64`, plus mask and maskz variants, implemented with `simd_mul`.
- Mask-register utilities: conversion between `__mmask8` and `u32`, 8-bit and 16-bit mask addition/logical/test helpers, 8-bit mask shifts, raw load/store helpers, vector-to-mask sign extraction helpers, and mask-to-vector expansion helpers.
- Range operations: visible definitions cover `_mm512_range_round_pd`, `_mm512_mask_range_round_pd`, `_mm512_maskz_range_round_pd`, non-SAE `pd` forms for 128/256/512-bit vectors, and the 512-bit `ps` SAE forms. The final visible item is only the signature of `_mm_range_ps`.

API attributes are part of the public contract:

- `#[target_feature(enable = "avx512dq")]` appears on full-width AVX-512DQ operations.
- `#[target_feature(enable = "avx512dq,avx512vl")]` appears on 128-bit and 256-bit VL forms.
- `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]` marks these wrappers as stable public intrinsics.
- Many `const fn` wrappers carry `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`.
- Immediate and rounding parameters use const generics plus `#[rustc_legacy_const_generics(...)]` for legacy intrinsic call syntax.

## Control Flow

Most functions follow a small wrapper pattern rather than complex branching:

- Unmasked forms compute the operation directly, often through a lower-level architecture intrinsic such as `vcvtqq2pd_512`, `vcvttpd2qq_512`, `vrangepd_512`, or through portable SIMD intrinsics such as `simd_and`, `simd_or`, `simd_xor`, `simd_mul`, and `simd_shuffle!`.
- Masked forms either call the unmasked operation and merge with `src` using `simd_select_bitmask(k, computed, src_lanes)`, or call a backend intrinsic that accepts `src` and `k` directly.
- Maskz forms either call the masked form with a zero vector source or call `simd_select_bitmask` with a `ZERO` vector.
- Non-rounding conversion wrappers generally use `_MM_FROUND_CUR_DIRECTION`; `_round` and `_round...` variants validate `ROUNDING` or `SAE` const parameters and pass them to the backend intrinsic.
- Extract and insert operations branch on `IMM8 & mask` inside `match` expressions after compile-time range checks. The branch is const-generic controlled, so valid codegen should fold it for constant immediates.
- Range wrappers validate `IMM8` as a 4-bit immediate. The SAE variants additionally validate `SAE`, then delegate to mask forms or call `vrangepd_*` / `vrangeps_512`.

There is no module-level initialization, no loops, and no persistent control state in this chunk. Control flow is dominated by wrapper delegation and immediate-argument validation macros.

## State And Data Effects

The module has no global mutable state. Most APIs are pure with respect to Rust memory: they consume vector/mask values and return vector/mask values. Observable effects are limited to:

- Floating-point conversion and range instructions may depend on MXCSR rounding mode when `_MM_FROUND_CUR_DIRECTION` is used. SAE-controlled variants may suppress exceptions according to the `SAE` immediate.
- Masked wrappers preserve inactive lanes from `src`; maskz wrappers replace inactive lanes with zero. Correct lane count matters: `__mmask16` is used for 16 packed 32-bit lanes, while many 64-bit-lane operations use `__mmask8`.
- `_kortest_mask8_u8`, `_ktest_mask16_u8`, and `_ktest_mask8_u8` write a result byte through an output pointer supplied by the caller.
- `_load_mask8` reads through a raw `*const __mmask8`; `_store_mask8` writes through a raw `*mut __mmask8`.
- Unmasked conversion wrappers that use undefined source vectors, such as some conversion helpers delegating to masked forms with all mask bits set, rely on every relevant result lane being overwritten.

The unsafe blocks are primarily representation casts between Rust SIMD/vector wrapper types and backend vector types. The caller-facing unsafety is only on raw-pointer helpers in this chunk.

## Dependencies

Internal dependencies visible in this chunk:

- Type definitions and many helper intrinsics from `crate::core_arch::x86::*`, including `__m*` vector types, `__mmask*` mask types, zero/undefined/set helpers, comparison helpers, movement helpers, and rounding constants such as `_MM_FROUND_CUR_DIRECTION`.
- Portable SIMD vector aliases and lane conversions from `crate::core_arch::simd::*`, such as `f32x4`, `f32x8`, `f32x16`, `f64x2`, `f64x4`, `f64x8`, `i32x8`, `i32x16`, `i64x2`, `i64x4`, `i64x8`, `u32x16`, `u64x8`, and their `ZERO` constants.
- Compiler SIMD intrinsics from `crate::intrinsics::simd::*`, including `simd_and`, `simd_or`, `simd_xor`, `simd_mul`, `simd_select_bitmask`, and `simd_shuffle!`.
- Architecture backend intrinsics with names such as `vcvtqq2pd_*`, `vcvtuqq2pd_*`, `vcvtpd2qq_*`, `vcvttpd2qq_*`, `vcvttps2uqq_*`, `vrangepd_*`, and `vrangeps_512`.
- Assertion macros such as `static_assert_uimm_bits!`, `static_assert_rounding!`, and `static_assert_sae!`, which enforce valid const-generic immediate domains.
- Test-only `assert_instr` attributes encode expected instruction mnemonics and immediate examples, but the test module itself starts after this chunk.

The file depends on neighboring x86 modules for the non-DQ helpers it calls, for example `_mm_and_pd`, `_mm256_and_ps`, `_mm_setzero_*`, `_mm512_set1_epi64`, `_mm*_maskz_mov_epi*`, and `_mm*_cmplt_epi*`.

## Risks And Invariants

- Target-feature annotations must match the instruction width. Accidentally dropping `avx512vl` from 128/256-bit forms, or adding it incorrectly to 512-bit-only forms, changes runtime feature requirements and codegen availability.
- Mask type and lane count must match the operation. A `__mmask8` is correct for up to eight 64-bit lanes and for several narrow return vectors; `__mmask16` is required for 16 packed 32-bit lanes. Using the wrong mask width can silently preserve or zero the wrong lanes.
- `simd_select_bitmask` operand order is semantically important: selected/computed lanes must be first and fallback `src` or zero lanes second. Reversing them would invert mask semantics.
- Immediate validation is part of sound API behavior and expected LLVM lowering. Extract/insert immediates are usually 1- or 2-bit values; range immediates are 4-bit values; rounding/SAE immediates have separate validation macros.
- Conversion wrappers that use undefined vectors as masked sources are only correct when the active mask covers all lanes that become observable. A future change to those masks could expose undefined lane contents.
- `transmute` casts assume identical vector sizes and layouts between Rust wrapper types and SIMD lane types. Any type-shape change in shared x86 SIMD definitions would need coordinated updates.
- Pointer helpers are unsafe for alignment, validity, aliasing, and lifetime reasons. They are intentionally thin wrappers over loads/stores and do not check null or provenance.
- The chunk boundary is mid-item at `_mm_range_ps`; treating lines 1-5437 as a standalone Rust unit would be syntactically incomplete because the function body begins on line 5438.

## Unresolved Cross-Chunk References

- `_mm_range_ps` is only introduced at line 5437; its body and the rest of the single-precision range wrappers are in the next chunk.
- Later parts of `avx512dq.rs` contain additional AVX-512DQ intrinsic families, including the remainder of `Range`, `Reduce`, `FP-Class`, and the `mod tests` module starting after line 7383.
- The backend intrinsic definitions/lowering for `vcvt*`, `vrange*`, and mask-register operations are outside this file slice, so exact LLVM intrinsic signatures and instruction selection are external.
- Helper intrinsics imported from other x86 modules, especially SSE/AVX base operations and mask movement/comparison helpers, are not defined in this chunk.
- The compile-test expectations attached through `#[cfg_attr(test, assert_instr(...))]` are visible, but the runtime and codegen tests validating these wrappers are outside the requested range.
