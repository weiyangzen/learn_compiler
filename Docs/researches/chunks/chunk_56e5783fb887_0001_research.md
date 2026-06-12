# Chunk Research: chunk_56e5783fb887_0001

Source path: `sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/avx512f.rs`  
Line range: 1-5144

## Scope

This chunk opens the AVX-512F x86 intrinsic module and defines the first large block of public Rust wrappers for 512-bit SIMD operations. It covers imports, test-only instruction assertions, arithmetic/min/max/sqrt/fused-multiply-add families, approximate reciprocal and reciprocal-square-root families, exponent and mantissa extraction, embedded-rounding and SAE variants, and the first float-to-integer conversion wrappers.

The chunk ends at documentation for `_mm512_mask_cvtps_epu32`; that function body starts after line 5144 and must be handled by the next chunk. Several helpers invoked here are also defined outside this chunk, including zero/set/and constructors later in the same file, LLVM extern bindings near the file tail, enum constants, and macro definitions in the x86 macro module.

## Public API Surface

All public functions in this chunk are `#[inline]`, `#[target_feature(enable = "avx512f")]`, and `pub unsafe fn`. Test builds attach `#[cfg_attr(test, assert_instr(...))]` to assert expected instruction lowering.

Core integer and floating arithmetic families:

- Absolute value: `_mm512_abs_epi32`, `_mm512_mask_abs_epi32`, `_mm512_maskz_abs_epi32`, `_mm512_abs_epi64`, `_mm512_mask_abs_epi64`, `_mm512_maskz_abs_epi64`, plus floating `_mm512_abs_ps`, `_mm512_mask_abs_ps`, `_mm512_abs_pd`, `_mm512_mask_abs_pd`.
- Add/subtract/multiply/divide: `_mm512_add_*`, `_mm512_sub_*`, `_mm512_mul_*`, `_mm512_div_*` for `epi32`, `epi64`, `ps`, and `pd` where AVX-512F supports them. Most families include writemask and zeromask variants.
- Integer multiply variants: `_mm512_mul_epi32`, `_mm512_mullo_epi32`, `_mm512_mullox_epi64`, `_mm512_mul_epu32`, with mask/maskz forms where present.
- Min/max: signed and unsigned integer min/max for 32-bit and 64-bit lanes plus `ps`/`pd` float min/max, again with mask/maskz wrappers.
- Square root: `_mm512_sqrt_ps`, `_mm512_sqrt_pd`, and mask/maskz variants.

Fused floating-point families:

- Basic fused multiply/add/subtract: `_mm512_fmadd_{ps,pd}`, `_mm512_fmsub_{ps,pd}`, `_mm512_fnmadd_{ps,pd}`, `_mm512_fnmsub_{ps,pd}`.
- Alternating add/subtract forms: `_mm512_fmaddsub_{ps,pd}` and `_mm512_fmsubadd_{ps,pd}`.
- Each fused family has mask, maskz, and mask3 variants. Mask variants copy unselected lanes from the first arithmetic operand; mask3 variants copy from `c`; maskz variants zero unselected lanes.

Approximation and decomposition APIs:

- Approximate reciprocal and reciprocal square root: `_mm512_rcp14_{ps,pd}` and `_mm512_rsqrt14_{ps,pd}`, with mask/maskz forms.
- Exponent extraction: `_mm512_getexp_{ps,pd}` and mask/maskz forms.
- Mantissa normalization: `_mm512_getmant_{ps,pd}` and mask/maskz forms using `_MM_MANTISSA_NORM_ENUM` and `_MM_MANTISSA_SIGN_ENUM`.

Embedded rounding / SAE APIs:

- Rounding forms of add/sub/mul/div/sqrt and all fused multiply-add/sub families, named `_mm512_*_round_{ps,pd}`.
- SAE forms of min/max/getexp/getmant, named `_mm512_*_round_{ps,pd}` where the immediate argument is `sae`.
- These functions use `#[rustc_args_required_const(...)]` for immediate control operands and dispatch through local `macro_rules! call` closures plus `constify_imm4_round!`, `constify_imm4_sae!`, `constify_imm4_mantissas!`, or `constify_imm4_mantissas_sae!`.

Conversion APIs at the chunk end:

- `_mm512_cvtps_epi32`, `_mm512_mask_cvtps_epi32`, and `_mm512_maskz_cvtps_epi32` convert `__m512` float lanes to signed 32-bit integer lanes through `vcvtps2dq`.
- `_mm512_cvtps_epu32` converts `__m512` float lanes to unsigned 32-bit integer lanes through `vcvtps2udq`.
- The doc comment for `_mm512_mask_cvtps_epu32` begins at lines 5142-5144 but the signature/body are outside this chunk.

## Control Flow and Implementation Patterns

The module is intentionally flat: each intrinsic wrapper directly computes a result and returns it, with no persistent state and no complex branching. Control flow mostly consists of:

- Reinterpreting Rust SIMD wrapper types with `.as_i32x16()`, `.as_i64x8()`, `.as_u32x16()`, `.as_f32x16()`, or `.as_f64x8()`.
- Calling generic SIMD operators such as `simd_add`, `simd_sub`, `simd_mul`, `simd_div`, `simd_gt`, `simd_lt`, `simd_ge`, `simd_le`, `simd_select`, and `simd_select_bitmask`.
- Calling LLVM-backed AVX-512 intrinsics such as `vaddps`, `vaddpd`, `vdivps`, `vdivpd`, `vsqrtps`, `vsqrtpd`, `vfmadd132ps`, `vfmadd132pd`, `vfmaddsub213ps`, `vfmaddsub213pd`, `vrcp14ps`, `vrsqrt14pd`, `vgetexpps`, `vgetmantpd`, `vcvtps2dq`, and `vcvtps2udq`.
- Constructing zero vectors either with `mem::zeroed()` for raw vector types or `_mm512_setzero_*()` helpers.
- Returning through `transmute` to convert between architecture wrapper types and raw SIMD vector representations.

Masking follows a consistent convention:

- Full-mask wrappers pass literal masks such as `0b11111111_11111111` for 16-lane `ps`/i32 operations and `0b11111111` for 8-lane `pd`/i64 operations.
- Writemask wrappers either call a lower-level masked intrinsic with `src` as the passthrough operand or compute an unmasked result and merge with `simd_select_bitmask(k, computed, src)`.
- Zeromask wrappers use a zero vector as passthrough or select fallback.
- Mask widths align with lane counts: `__mmask16` for 16 x 32-bit lanes and `__mmask8` for 8 x 64-bit lanes.

Some hardware operations are synthesized:

- Integer absolute value computes `zero - a`, compares `a > 0`, then selects positive lanes from `a` and negative lanes from the subtraction.
- Floating absolute value clears the sign bit by constructing an integer all-lanes mask (`0x7fffffff` or `0x7fffffffffffffff`) and applying `_mm512_and_epi32` or `_mm512_and_epi64`.
- Fused subtract and negated fused operations are expressed through add-style FMA intrinsics by negating `a` and/or `c` with `simd_sub(zero, operand)`.

## State and Data Model

This chunk has no module-level mutable state. All state is per-call local:

- Input and output vector wrapper types are `__m512`, `__m512d`, and `__m512i`.
- Masks are value parameters of type `__mmask16` or `__mmask8`.
- Immediate control values for rounding, SAE, mantissa interval, and mantissa sign are function parameters constrained at compile time by `#[rustc_args_required_const]`.
- Temporary zero vectors are created as raw SIMD vector types or via zero constructors.
- Temporary results are generally kept as raw lane vectors before final `transmute`.

The chunk relies on Rust type-level lane width discipline rather than runtime validation. Passing a mask wider than the lane count is naturally truncated by the `__mmask8`/`__mmask16` type expected by each intrinsic.

## Dependencies

Imports at the top pull in:

- `crate::core_arch::simd::*` for portable SIMD vector types and operations.
- `crate::core_arch::simd_llvm::*` for LLVM intrinsic bindings used by wrappers.
- `crate::core_arch::x86::*` for x86/x86_64 SIMD wrapper types, constants, and helper intrinsics.
- `crate::mem::{self, transmute}` and `crate::ptr`; `ptr` is imported here but not visibly used in this line range.
- `stdarch_test::assert_instr` under `#[cfg(test)]`.

Important cross-file or later-file dependencies visible from this chunk:

- `constify_imm4_round!`, `constify_imm4_sae!`, `constify_imm4_mantissas!`, and `constify_imm4_mantissas_sae!` are macro definitions outside this file chunk, in the x86 macro support.
- Rounding constants such as `_MM_FROUND_CUR_DIRECTION` and enum aliases such as `_MM_MANTISSA_NORM_ENUM` and `_MM_MANTISSA_SIGN_ENUM` are not defined in this chunk.
- Helper intrinsics called before their definitions include `_mm512_setzero_ps`, `_mm512_setzero_pd`, `_mm512_setzero_si512`, `_mm512_set1_epi32`, `_mm512_set1_epi64`, `_mm512_and_epi32`, and `_mm512_and_epi64`; they appear later in the same source file.
- LLVM extern declarations for many `v*` functions are near the bottom of `avx512f.rs`, outside this chunk.

## Risks and Edge Cases

Correctness risks are mainly semantic drift between Rust wrappers, LLVM lowering, and Intel intrinsic contracts:

- The FMA family intentionally maps several subtract/negative variants through `vfmadd*` intrinsics plus explicit negation. This depends on LLVM preserving fused semantics and instruction selection comments already note that clang/GCC may emit different mnemonic variants.
- Floating min/max semantics around NaN, signed zero, and exception suppression are delegated to LLVM/native instructions; wrappers do not add Rust-side special-case handling.
- Rounding and SAE immediates are compile-time constrained, but invalid constant values still depend on the `constify_*` macros for acceptance/rejection behavior.
- `mem::zeroed()` is used for raw SIMD vector types; comments explicitly assert that all-zero is valid for integer vectors, and the same pattern is used for float vectors in fused negation code.
- Numerous functions use `transmute`, so ABI/layout assumptions for `__m512`, `__m512d`, `__m512i`, and raw SIMD vector types must remain consistent with the rest of `core_arch`.
- Some assert-instruction annotations use broad mnemonics such as `vfmadd` for multiple possible encoded instruction forms; tests may tolerate mnemonic aliases rather than one exact source-level operation.
- The import of `ptr` is unused within this chunk and may only be needed by later code in the same module.

## Unresolved Cross-Chunk References

- `_mm512_mask_cvtps_epu32` starts immediately after this chunk; only its documentation header is visible at lines 5142-5144.
- Follow-on conversion, rounding conversion, load/store, compare, set, bitwise, constants, extern declarations, and tests are outside this chunk.
- The helper functions used by early wrappers but defined later in the same file need correlation in later chunk reports to fully resolve call targets.
- The test module for `assert_instr` coverage is outside this chunk, so this report cannot confirm runtime/unit coverage for the wrappers listed here.
