# Chunk Research: chunk_788642d3667b_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`  
Line range: 4723-9577

## Scope

This chunk is a large middle slice of the AVX-512F Rust intrinsic wrapper module. It starts with the closing brace of a wrapper defined in the previous chunk, then defines 242 public intrinsic wrappers beginning in this range. The visible APIs are mostly pure lane-wise SIMD wrappers for fused floating-point arithmetic, reciprocal/reciprocal-square-root approximations, exponent and mantissa extraction, round/scale/fixup operations, ternary logic, and embedded-rounding arithmetic/FMA variants.

The file is a flat intrinsic facade: each public function is `#[inline]`, target-feature-gated, and maps Rust architecture wrapper types such as `__m512`, `__m512d`, `__m512i`, `__m256`, `__m256d`, `__m256i`, `__m128`, `__m128d`, and `__m128i` onto raw SIMD lane vectors or LLVM x86 intrinsic declarations.

## APIs Defined

Fused negative multiply-add/subtract wrappers:

- `_mm512_mask3_fnmadd_ps`, 256-bit and 128-bit `fnmadd_ps` mask/maskz/mask3 forms, and 512/256/128-bit `fnmadd_pd` forms.
- 512/256/128-bit `fnmsub_ps` and `fnmsub_pd` forms, including mask, maskz, and mask3 variants.
- These use `simd_fma(simd_neg(a), b, c)` for `fnmadd` and `simd_fma(simd_neg(a), b, simd_neg(c))` for `fnmsub`; masked variants merge with `a`, `c`, or zero depending on Intel's mask convention.

Approximation and decomposition wrappers:

- `_mm{512,256,}_rcp14_{ps,pd}` plus mask and maskz forms.
- `_mm{512,256,}_rsqrt14_{ps,pd}` plus mask and maskz forms.
- `_mm{512,256,}_getexp_{ps,pd}` plus mask and maskz forms.
- `_mm{512,256,}_roundscale_{ps,pd}` plus mask and maskz forms using const `IMM8`.
- `_mm{512,256,}_scalef_{ps,pd}` plus mask and maskz forms.
- `_mm{512,256,}_getmant_{ps,pd}` plus mask and maskz forms using const mantissa normalization and sign controls.

Immediate-controlled fixup and ternary logic wrappers:

- `_mm{512,256,}_fixupimm_{ps,pd}` plus mask and maskz forms. These take const `IMM8`, convert the integer control operand to `i32` or `i64` lane vectors, and dispatch to `vfixupimm*` or zero-masking `vfixupimm*z*` intrinsics.
- `_mm{512,256,}_ternarylogic_epi32` and `_mm{512,256,}_ternarylogic_epi64` plus mask and maskz forms. These constrain const `IMM8` to 8 bits and call `vpternlogd*` or `vpternlogq*`; mask forms select between the ternary result and `src`, while maskz forms select zero for inactive lanes.

Embedded-rounding 512-bit arithmetic wrappers:

- `_mm512_{add,sub,mul,div}_round_{ps,pd}` plus mask and maskz forms.
- `_mm512_sqrt_round_{ps,pd}` plus mask and maskz forms.
- `_mm512_fmadd_round_{ps,pd}`, `_mm512_fmsub_round_{ps,pd}`, `_mm512_fmaddsub_round_{ps,pd}`, and `_mm512_fmsubadd_round_{ps,pd}` plus mask, maskz, and mask3 forms visible up to `_mm512_maskz_fmsubadd_round_pd`.
- These use const `ROUNDING`, validate it with `static_assert_rounding!`, and call rounded LLVM intrinsic helpers such as `vaddps`, `vdivpd`, `vsqrtps`, `vfmadd132psround`, `vfmaddsubpdround`, or a negated-`c` variant for subtract/add semantics.

The final visible lines are only the documentation and attributes for `_mm512_mask3_fmsubadd_round_pd`; its signature and body are outside this chunk.

## Control Flow

There is no branching-heavy runtime control flow. Each wrapper follows one of a few straight-line patterns:

- Convert wrapper values into raw lane vectors using methods such as `as_f32x16`, `as_f64x8`, `as_i32x16`, `as_i64x8`, `as_f32x8`, `as_f64x4`, `as_f32x4`, or `as_f64x2`.
- Validate const operands with `static_assert_uimm_bits!(..., 8)`, `static_assert_uimm_bits!(NORM, 4)`, `static_assert_uimm_bits!(SIGN, 2)`, or `static_assert_rounding!(ROUNDING)`.
- Call a portable SIMD helper (`simd_fma`, `simd_neg`, `simd_select_bitmask`) or a specific LLVM-backed AVX-512 intrinsic wrapper (`vrcp14ps`, `vrndscaleps256`, `vscalefpd128`, `vfixupimmps`, `vpternlogq`, `vgetmantpd`, `vaddps`, `vfmaddsubpsround`, etc.).
- Convert raw lane vectors back to public architecture types with `transmute` where needed.

Masking has a consistent lane-wise flow:

- Full-width forms pass all-lane mask literals such as `0b11111111_11111111`, `0b11111111`, `0b00001111`, or `0b00000011`.
- Merge-mask forms preserve either `src`, `a`, or `c`, depending on the Intel intrinsic family. For example normal mask FMA forms preserve `a`, while mask3 forms preserve `c`.
- Zero-mask forms use `f32x*::ZERO`, `f64x*::ZERO`, integer zero vectors, or `_mm*_setzero_*()` helpers as the inactive-lane value.
- For 512-bit `ps` operations masks are `__mmask16`; for 512-bit `pd` and most 128/256-bit forms masks are `__mmask8`.

## State And Data Effects

The visible wrappers do not mutate Rust-visible state, allocate, dereference pointers, or access global data. Their state is entirely per-call:

- Input vectors and masks are passed by value.
- Const generic immediates encode rounding, fixup, ternary-logic, and mantissa-control behavior.
- Temporary raw lane vectors hold converted inputs and results before returning.
- Rounding-mode forms depend on the requested immediate; documentation notes `_MM_FROUND_CUR_DIRECTION` can use `MXCSR.RC` for current-direction rounding.

The main externally visible effects are CPU floating-point semantics: approximate reciprocal accuracy, exception behavior, MXCSR rounding-mode interaction for current-direction rounding, and hardware-specific NaN/signed-zero behavior are delegated to the corresponding AVX-512 instructions.

## Dependencies

This chunk depends on the surrounding module imports and definitions outside the line range:

- Public x86 SIMD wrapper types and mask types: `__m512`, `__m512d`, `__m512i`, `__m256`, `__m256d`, `__m256i`, `__m128`, `__m128d`, `__m128i`, `__mmask8`, and `__mmask16`.
- Raw SIMD lane types and constants: `f32x16`, `f32x8`, `f32x4`, `f64x8`, `f64x4`, `f64x2`, `i32x16`, `i32x8`, `i32x4`, `i64x8`, `i64x4`, and `i64x2`.
- Helper operations: `transmute`, `simd_fma`, `simd_neg`, `simd_select_bitmask`, `_mm*_setzero_ps`, `_mm*_setzero_pd`, and the `as_*` lane-conversion methods on wrapper types.
- Immediate validation macros and constants: `static_assert_uimm_bits!`, `static_assert_rounding!`, `_MM_FROUND_CUR_DIRECTION`, `_MM_MANTISSA_NORM_ENUM`, and `_MM_MANTISSA_SIGN_ENUM`.
- LLVM-backed x86 intrinsic bindings declared elsewhere in the same file, including the `vrcp14*`, `vrsqrt14*`, `vgetexp*`, `vrndscale*`, `vscalef*`, `vfixupimm*`, `vpternlog*`, `vgetmant*`, arithmetic-rounding, and FMA-rounding helper functions.
- Test-only `assert_instr` annotations verify expected lowering mnemonics such as `vfnmadd`, `vfnmsub`, `vrcp14ps`, `vrndscaleps`, `vfixupimmps`, `vpternlogd`, `vgetmantpd`, `vaddps`, and `vfmsubadd`.

Target features are part of the API contract. Full 512-bit wrappers require `#[target_feature(enable = "avx512f")]`; 128-bit and 256-bit forms in this chunk generally require `#[target_feature(enable = "avx512f,avx512vl")]`. Many early FMA wrappers are also marked `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`, while immediate-controlled wrappers use `#[rustc_legacy_const_generics(...)]`.

## Risks And Invariants

- Lane width and mask width must stay aligned. A wrong fallback vector or mask type can silently preserve or zero the wrong lanes.
- Merge source choice is semantic API surface. `_mask_` forms often preserve `a` or `src`, while `_mask3_` forms preserve `c`; swapping these would compile but violate Intel intrinsic behavior.
- Immediate operands must remain compile-time constrained. `IMM8`, `NORM`, `SIGN`, and `ROUNDING` validation prevents invalid instruction encodings and must match the intrinsic guide bit widths.
- Several subtract and negative fused forms are synthesized by negating operands and calling add-style FMA helpers. This relies on LLVM lowering to preserve fused operation semantics and acceptable instruction mnemonic variants; comments note that different compilers may emit different FMA mnemonics.
- Approximate reciprocal and reciprocal-square-root wrappers intentionally expose hardware approximation behavior with limited precision guarantees. They must not be treated as exact division or square root.
- `transmute` and wrapper `as_*` conversions depend on stable ABI/layout equivalence between public architecture types and raw SIMD lane vectors.
- Documentation comments use Intel intrinsic descriptions and links. Keeping Rust signatures, mask argument order, const-generic positions, and fallback semantics aligned with those docs is critical because these functions are public stable APIs.

## Unresolved Cross-Chunk References

- Line 4723 closes a function that began before this chunk; the preceding wrapper and its documentation are not visible here.
- `_mm512_mask3_fnmadd_ps` is visible, but the base `_mm512_fnmadd_ps` and other 512-bit `fnmadd_ps` variants it calls or complements are defined before this chunk.
- Many helper functions called here, including `_mm256_fnmadd_ps`, `_mm_fnmsub_pd`, `_mm512_setzero_ps`, and the LLVM intrinsic declarations for `v*` helpers, are outside this line range.
- The chunk ends at line 9577 after the attributes for `_mm512_mask3_fmsubadd_round_pd`; its function signature and body are in the following chunk.
- Tests for these wrappers, module imports, type aliases, constants, and macro definitions are outside this chunk and must be resolved by adjacent chunk reports or the final per-file merge.
