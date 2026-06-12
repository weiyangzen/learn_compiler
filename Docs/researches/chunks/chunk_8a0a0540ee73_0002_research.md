# Chunk Research: chunk_8a0a0540ee73_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512fp16.rs`
Line range: 5197-10424

## Scope

This chunk is a middle slice of Rust's `core_arch` AVX-512 FP16 intrinsic wrappers. It starts inside the body of the previous `_mm_mask_fcmadd_round_sch` implementation, then defines `_mm_maskz_fcmadd_round_sch` and a large sequence of public half-precision arithmetic intrinsics. The slice ends in the documentation for `_mm_mask_roundscale_round_sh`; that function body and subsequent `roundscale`/`scalef` APIs continue after this chunk.

The visible APIs are all Rust wrappers around x86 AVX-512 FP16 operations on `__m128h`, `__m256h`, and `__m512h`, with mask widths `__mmask8`, `__mmask16`, and `__mmask32`. Most functions are marked `#[stable(feature = "stdarch_x86_avx512fp16", since = "1.94.0")]`, `#[inline]`, and `#[target_feature(enable = "avx512fp16")]`; 128-bit and 256-bit packed forms usually also require `avx512vl`. Many packed fused operations are `pub const fn` under `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`, while wrappers that require LLVM/x86 builtins with immediate rounding/SAE operands are ordinary `pub fn`.

## APIs Defined

The chunk defines these main API families:

- `_mm_maskz_fcmadd_round_sch`: scalar half-complex fused multiply-add with conjugation and explicit rounding. The mask-zero variant is visible; the matching nonzero-mask body starts before the chunk.
- Packed fused multiply-add/subtract families over 128/256/512-bit half vectors: `_mm*_fmadd_ph`, `_mm*_fmsub_ph`, `_mm*_fnmadd_ph`, `_mm*_fnmsub_ph`, `_mm*_fmaddsub_ph`, and `_mm*_fmsubadd_ph`, each with unmasked, writemask, mask3, and zeromask forms.
- Scalar low-lane fused half operations: `_mm_fmadd_sh`, `_mm_fmsub_sh`, `_mm_fnmadd_sh`, `_mm_fnmsub_sh` and their mask, mask3, maskz, and explicit-rounding variants.
- 512-bit explicit-rounding variants for packed fused operations: `_mm512_*_round_ph` plus mask, mask3, and maskz wrappers.
- Approximate reciprocal and reciprocal-square-root wrappers: `_mm*_rcp_ph`, `_mm*_rsqrt_ph`, scalar `_mm_rcp_sh`, `_mm_rsqrt_sh`, and their mask/maskz forms.
- Square-root wrappers: `_mm*_sqrt_ph`, `_mm_sqrt_sh`, and 512-bit/scalar explicit-rounding forms with mask/maskz variants.
- Half max/min comparison wrappers: `_mm*_max_ph`, `_mm*_min_ph`, scalar `_mm_max_sh`, `_mm_min_sh`, and 512-bit/scalar SAE forms. Their docs explicitly note that they do not implement IEEE 754 min/max behavior for NaNs or signed zero.
- Exponent extraction wrappers: `_mm*_getexp_ph`, `_mm_getexp_sh`, and 512-bit/scalar SAE forms.
- Mantissa normalization wrappers: `_mm*_getmant_ph` and `_mm_getmant_sh` with `NORM`, `SIGN`, and optional `SAE` const generics. These combine `(SIGN << 2) | NORM` into the immediate passed to the backend builtin.
- Roundscale wrappers through `_mm_roundscale_round_sh`: packed 128/256/512-bit forms and scalar low-lane forms with `IMM8` and optional `SAE` const generics. The chunk includes the wrapper call to `_mm_mask_roundscale_round_sh` but not that callee's definition.

## Control Flow

The control flow is intentionally shallow and wrapper-like:

- Most packed unmasked operations call a single SIMD intrinsic or builtin, such as `simd_fma`, `simd_fsqrt`, `vrcpph_*`, `vrsqrtph_*`, `vmaxph_*`, `vminph_*`, `vgetexpph_*`, `vgetmantph_*`, or `vrndscaleph_*`.
- Writemask wrappers compute the full operation and then call `simd_select_bitmask(k, computed, passthrough)`, where the passthrough is usually `src`, `a`, or `c` depending on the Intel intrinsic form.
- Zeromask wrappers use the same selection pattern with `_mm*_setzero_ph()` or `f16x8::ZERO.as_m128h()` as the false value.
- Mask3 fused forms use `c` as the passthrough operand, matching Intel's mask3 convention.
- Scalar low-lane fused forms extract element 0 with `simd_extract!`, compute the fused result using `fmaf16` or `vfmaddsh`, then reinsert element 0 with `simd_insert!`. The upper seven lanes are preserved from either `a` or `c`, according to the documented intrinsic form.
- Scalar mask and maskz forms branch only on `k & 1 != 0`; higher mask bits are ignored for the computed low element, though some scalar backend builtins still receive the full mask.
- `_mm*_fmaddsub_ph` computes both add and subtract variants and uses `simd_shuffle!` to interleave alternating lanes. `_mm*_fmsubadd_ph` is implemented by negating `c` and delegating to the corresponding `fmaddsub` function.
- Public default-rounding wrappers usually delegate to explicit-rounding or SAE variants with `_MM_FROUND_CUR_DIRECTION`. Const generic immediate validation happens before backend calls via `static_assert_rounding!`, `static_assert_sae!`, and `static_assert_uimm_bits!`.

## State And Data Effects

The functions do not maintain Rust-side mutable state. They are pure vector/scalar computations from their arguments, except for floating-point exception and rounding behavior controlled by MXCSR, immediate rounding modes, or SAE operands.

Important data effects are:

- Lane-wise fused operations preserve single-rounding semantics via `simd_fma`, `fmaf16`, or AVX-512 FP16 builtins rather than separate multiply and add/subtract steps.
- Masked functions preserve passthrough lanes exactly when the corresponding mask bit is clear; maskz functions produce half-precision positive zero in inactive lanes or the inactive scalar result lane.
- Scalar `_sh` APIs update only lane 0 and preserve upper lanes from the documented source vector, typically `a` for ordinary forms and `c` for mask3 forms.
- Approximate reciprocal and reciprocal-square-root functions deliberately return approximation results with documented maximum relative error less than `1.5*2^-12`.
- `getexp` exposes exponent information roughly equivalent to `floor(log2(x))` in half precision.
- `getmant` normalizes mantissas according to `NORM` and applies sign control according to `SIGN`; invalid immediates are rejected by compile-time assertions.
- `roundscale` rounds to the number of fraction bits specified by `IMM8`, with the rounding mode embedded in the immediate and optional SAE in the 512/scalar round forms.

## Dependencies

- The file imports `crate::core_arch::{simd::*, x86::*}` and `crate::intrinsics::{fmaf16, simd::*}` near the top of `avx512fp16.rs`. This chunk depends on the vector types, mask types, zero/undefined constructors, transmute helpers, and SIMD intrinsics from those imports.
- Public ABI types such as `__m128h`, `__m256h`, `__m512h`, `__mmask8`, `__mmask16`, `__mmask32`, `_MM_MANTISSA_NORM_ENUM`, and `_MM_MANTISSA_SIGN_ENUM` are defined outside this chunk in the x86 module.
- Compile-time validation macros `static_assert_rounding!`, `static_assert_sae!`, and `static_assert_uimm_bits!` are defined outside this file's visible range.
- Many backend functions used here are declared later in the same file in an `unsafe extern "unadjusted"` block, including `vfmaddph_512`, `vfmsubph_512`, `vfmaddsh`, `vrcpph_*`, `vrsqrtph_*`, `vsqrtph_512`, `vsqrtsh`, `vmaxph_*`, `vminph_*`, `vgetexpph_*`, `vgetexpsh`, `vgetmantph_*`, `vgetmantsh`, `vrndscaleph_*`, and `vrndscalesh`.
- Test-time instruction expectations are expressed with `#[cfg_attr(test, assert_instr(...))]`. The actual assertion machinery and generated code checks are outside the chunk.
- Intel intrinsic naming and semantics are the external contract mirrored by these wrappers. The links in doc comments point to Intel's Intrinsics Guide entries for each wrapper.

## Risks And Invariants

- Mask passthrough source selection is a key invariant. A writemask wrapper preserving `a` versus `src` versus `c` changes observable lane values even if the computed lane formula is correct.
- Scalar `_sh` functions must update only the low half lane and preserve the correct upper lanes. The chunk uses manual extract/compute/insert for const scalar fused operations, which makes source-vector choice especially important.
- Negated fused families must preserve fused single-rounding behavior. Rewriting them as separate multiply/subtract operations would change precision and exception behavior.
- Rounding and SAE immediates must stay compile-time constants with the correct legacy const-generic ordering. The `#[rustc_legacy_const_generics(...)]` indices are part of the public intrinsic call surface.
- `getmant` immediate packing must remain `(SIGN << 2) | NORM`; swapped fields or wider accepted immediates would call a different hardware operation mode.
- 128/256-bit packed operations require `avx512vl` in addition to `avx512fp16`; 512-bit packed and most scalar forms require only `avx512fp16` as shown. Incorrect `target_feature` annotations would either overconstrain or unsafely expose instructions.
- `_mm*_max_*` and `_mm*_min_*` intentionally do not implement IEEE 754 min/max for NaN and signed-zero cases. Consumers expecting IEEE behavior need different APIs.
- Approximate `rcp`/`rsqrt` APIs should not be documented or tested as exact reciprocal/sqrt operations.
- The range starts and ends mid-family. Local completeness checks must not assume this chunk contains all complex fused operations before it or all scalar roundscale forms after it.

## Unresolved Cross-Chunk References

- Lines before 5197 contain the start of `_mm_mask_fcmadd_round_sch`; this chunk only shows its final `static_assert_rounding!`, `vfcmaddcsh_mask`, and `_mm_move_ss` return sequence before defining `_mm_maskz_fcmadd_round_sch`.
- The broader complex FP16 intrinsic section before this chunk likely defines the companion `fcmadd`/`fcmul` forms and helper patterns used by `_mm_maskz_fcmadd_round_sch`.
- Lines after 10424 complete the scalar roundscale explicit-rounding family: `_mm_mask_roundscale_round_sh`, `_mm_maskz_roundscale_round_sh`, and then the subsequent FP16 `scalef` APIs.
- Backend extern declarations are later in the same source file, outside this chunk; this report infers their role from calls visible here and symbol names.
- Type definitions, zero/undefined constructors, mantissa constants, rounding constants, validation macros, and test assertion infrastructure are outside this chunk but required for compilation and correct public API behavior.
