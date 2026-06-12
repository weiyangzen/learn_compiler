# Chunk Research: chunk_a4779c183e80_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512fp16.rs`
Line range: 1-5196

## Scope

This chunk is the opening implementation section of the AVX512-FP16 x86 intrinsic wrapper module. It starts with imports and covers constructors, casts, comparisons, scalar and packed loads/stores, basic arithmetic, complex multiply/conjugate helpers, and the first part of complex fused multiply-add wrappers. The chunk ends inside `_mm_mask3_fcmadd_round_sch`, so that function's implementation and later APIs continue outside this range.

## APIs Covered

The module imports `asm`, SIMD helpers from `crate::core_arch::simd`, x86 items from `crate::core_arch::x86`, `fmaf16` plus SIMD intrinsics from `crate::intrinsics`, and `ptr`. In this range `fmaf16` is imported but not yet visibly used.

Constructor and initialization APIs:

- `_mm_set_ph`, `_mm256_set_ph`, `_mm512_set_ph` build `__m128h`, `__m256h`, and `__m512h` from arguments supplied high-to-low but stored in lane order low-to-high.
- `_mm_set_sh` places one `f16` in lane 0 and zeroes the remaining seven `__m128h` lanes.
- `_mm_set1_ph`, `_mm256_set1_ph`, `_mm512_set1_ph` splat a scalar `f16` through `f16x8`, `f16x16`, or `f16x32` and transmute to public vector types.
- `_mm_setr_ph`, `_mm256_setr_ph`, `_mm512_setr_ph` build vectors from arguments already supplied in low-to-high lane order.
- `_mm_setzero_ph`, `_mm256_setzero_ph`, `_mm512_setzero_ph` return zero vectors.
- `_mm_undefined_ph`, `_mm256_undefined_ph`, `_mm512_undefined_ph` document Intel-style undefined values but currently return zero vectors.

Cast and lane-width conversion APIs:

- Bit reinterpret casts between FP16 vectors and `__m128d`/`__m256d`/`__m512d`, `__m128`/`__m256`/`__m512`, and integer vectors `__m128i`/`__m256i`/`__m512i` are implemented with `transmute`.
- Narrowing casts from wider FP16 vectors to lower halves use `simd_shuffle!`, for example `_mm256_castph256_ph128`, `_mm512_castph512_ph128`, and `_mm512_castph512_ph256`.
- Widening casts with undefined upper lanes use `simd_shuffle!` and `_mm_undefined_ph`/`_mm256_undefined_ph`; zero-extension variants use `_mm_setzero_ph` or `_mm256_setzero_ph`.

Comparison APIs:

- Packed compare wrappers produce masks: `_mm_cmp_ph_mask`, `_mm_mask_cmp_ph_mask`, `_mm256_cmp_ph_mask`, `_mm256_mask_cmp_ph_mask`, `_mm512_cmp_ph_mask`, `_mm512_mask_cmp_ph_mask`, `_mm512_cmp_round_ph_mask`, and `_mm512_mask_cmp_round_ph_mask`.
- Scalar half compare wrappers include `_mm_cmp_round_sh_mask`, `_mm_mask_cmp_round_sh_mask`, `_mm_cmp_sh_mask`, `_mm_mask_cmp_sh_mask`, `_mm_comi_round_sh`, `_mm_comi_sh`, ordered convenience wrappers `_mm_comieq_sh` through `_mm_comineq_sh`, and unordered/no-QNaN-signal convenience wrappers `_mm_ucomieq_sh` through `_mm_ucomineq_sh`.
- Const generic immediates are guarded by `static_assert_uimm_bits!(IMM5, 5)`, `static_assert_sae!(SAE)`, and default to `_MM_FROUND_CUR_DIRECTION` where no explicit SAE/rounding parameter is exposed.

Memory and scalar move APIs:

- Aligned loads/stores for packed `f16` vectors are direct pointer casts and dereferences: `_mm_load_ph`, `_mm256_load_ph`, `_mm512_load_ph`, `_mm_store_ph`, `_mm256_store_ph`, and `_mm512_store_ph`.
- Unaligned loads/stores use `ptr::read_unaligned` and `ptr::write_unaligned`.
- `_mm_load_sh` and `_mm_store_sh` move only the low half lane.
- `_mm_mask_load_sh`, `_mm_maskz_load_sh`, and `_mm_mask_store_sh` use inline `asm!` for scalar masked memory operations.
- `_mm_move_sh`, `_mm_mask_move_sh`, and `_mm_maskz_move_sh` insert the low lane from `b`, `src`, or zero according to bit 0 of the mask while preserving upper lanes from `a`.

Basic arithmetic APIs:

- Packed add/sub/mul/div exist for 128, 256, and 512 bit widths with unmasked, merge-masked, and zero-masked variants.
- Non-rounding packed operations use `simd_add`, `simd_sub`, `simd_mul`, or `simd_div`; masked variants compute the full result and select with `simd_select_bitmask`.
- 512-bit explicit-rounding packed operations call target intrinsics `vaddph`, `vsubph`, `vmulph`, and `vdivph` after `static_assert_rounding!(ROUNDING)`.
- Scalar half add/sub/mul/div have explicit-rounding wrappers calling `vaddsh`, `vsubsh`, `vmulsh`, and `vdivsh`. Non-rounding const scalar variants extract lane 0, perform the Rust `f16` operation, and insert the result into `a`.

Complex multiply and conjugation APIs:

- Packed complex multiply wrappers `_mm*_mul_pch` and aliases `_mm*_fmul_pch` use `vfmulcph_*` target intrinsics for 128/256/512 bit vectors, with 512-bit round forms adding `ROUNDING`.
- Scalar complex multiply wrappers `_mm_mul_sch`, `_mm*_fmul_sch`, and their masks use `vfmulcsh` target intrinsics or delegate through the rounded scalar implementation.
- Conjugating complex multiply wrappers `_mm*_cmul_pch`, `_mm*_fcmul_pch`, `_mm_cmul_sch`, `_mm_fcmul_sch`, and their masked/rounding forms delegate to `vfcmulcph_*` or `vfcmulcsh`.
- `_mm_abs_ph`, `_mm256_abs_ph`, and `_mm512_abs_ph` clear sign bits by transmuting to integer vectors and ANDing with `i16::MAX` splats.
- `_mm_conj_pch`, `_mm256_conj_pch`, and `_mm512_conj_pch` flip the imaginary half of each complex pair by XORing with `i32::MIN` splats; masked forms select between the conjugated value and `src` or zero.

Complex fused multiply-add APIs:

- `_mm*_fmadd_pch` and `_mm*_fcmadd_pch` families cover packed complex FMA and conjugating complex FMA for 128/256/512 bit widths, including unmasked, merge-masked, mask3, zero-masked, and 512-bit explicit-rounding variants.
- The 128/256 packed forms call `vfmaddcph_mask3_128`, `vfmaddcph_maskz_128`, `vfmaddcph_mask3_256`, `vfmaddcph_maskz_256`, and corresponding `vfcmaddcph_*` intrinsics.
- The 512-bit packed forms route through explicit-rounding wrappers and call `vfmaddcph_mask3_512`, `vfmaddcph_maskz_512`, `vfcmaddcph_mask3_512`, and `vfcmaddcph_maskz_512`.
- Scalar complex FMA forms call `vfmaddcsh_mask` or `vfcmaddcsh_mask`, then repair upper lanes with `_mm_move_ss` or `_mm_mask_move_ss` after transmuting through `__m128`.

## Control Flow

The dominant control-flow pattern is thin delegation. Public unmasked functions generally call their masked, mask3, rounded, or lower-level target-intrinsic variant with all mask bits enabled. Merge-masked variants compute the masked target result and select disabled lanes from a source operand. Zero-masked variants use zero vectors as the fallback.

Const generic validation is front-loaded immediately before target intrinsic calls. Packed compare and rounded arithmetic wrappers call static assertion macros before invoking LLVM/platform intrinsics. For scalar `sh` non-rounding arithmetic and move operations, the only conditional control flow is checking mask bit 0 to decide whether to use the computed low-lane value, a source low-lane value, or zero.

Complex FMA control flow has a few special cases matching clang behavior comments. Some merge-masked forms call the mask3 intrinsic using the actual mask, then apply an explicit `simd_select_bitmask` or `_mm_mask_move_ss` to restore disabled lanes from operand `a`.

## State and Data Semantics

There is no persistent module state. All state is in vector values, mask values, pointer memory, and processor floating-point control implied by AVX512 rounding modes.

Mask widths differ by operation family:

- `__mmask8` is used for 128-bit FP16 lanes and for 128/256-bit packed complex operations where each mask bit represents a complex pair.
- `__mmask16` is used for 256-bit FP16 lane operations and for 512-bit packed complex operations.
- `__mmask32` is used for 512-bit packed FP16 lane operations.

Scalar `sh` functions operate on the low half lane and preserve upper lanes from a specified source, typically `a`, `src`, or `c` depending on Intel intrinsic semantics. Scalar complex `sch` functions operate on the low complex pair, effectively the low two half lanes, and preserve upper six half lanes using `__m128` move helpers after transmutation.

The "undefined" constructors are deliberately implemented as zero vectors, and widening casts that reference undefined upper lanes therefore effectively zero those lanes in practice.

## Dependencies

Internal dependencies visible in this chunk:

- Vector wrapper types and masks: `__m128h`, `__m256h`, `__m512h`, `__m128`, `__m256`, `__m512`, `__m128d`, `__m256d`, `__m512d`, `__m128i`, `__m256i`, `__m512i`, `__mmask8`, `__mmask16`, `__mmask32`.
- SIMD helper macros/functions: `transmute`, `simd_shuffle!`, `simd_extract!`, `simd_insert!`, `simd_select_bitmask`, `simd_add`, `simd_sub`, `simd_mul`, `simd_div`.
- Vector constants/conversions: `f16x8::ZERO`, `f16x16::ZERO`, `f16x32::ZERO`, `.as_m128h()`, `.as_m256h()`, `.as_m512h()`.
- Immediate validators: `static_assert_uimm_bits!`, `static_assert_sae!`, `static_assert_rounding!`.
- AVX512-FP16 target intrinsics: `vcmpph_128`, `vcmpph_256`, `vcmpph_512`, `vcmpsh`, `vcomish`, `vaddph`, `vaddsh`, `vsubph`, `vsubsh`, `vmulph`, `vmulsh`, `vdivph`, `vdivsh`, `vfmulcph_*`, `vfmulcsh`, `vfcmulcph_*`, `vfcmulcsh`, `vfmaddcph_*`, `vfmaddcsh_mask`, `vfcmaddcph_*`, and `vfcmaddcsh_mask`.
- Existing integer/float x86 helpers: `_mm*_and_si*`, `_mm*_xor_si*`, `_mm*_set1_epi16`, `_mm*_set1_epi32`, `_mm_move_ss`, and `_mm_mask_move_ss`.
- Inline assembly dependencies: `asm!`, `vpl!`, `vps!`, `xmm_reg`, `kreg`, and memory pointer operands.

Feature-gating dependencies are explicit on each API through `#[target_feature(enable = "avx512fp16")]`, often with `avx512vl` for 128/256-bit vector-length forms. Most stable APIs are annotated `#[stable(feature = "stdarch_x86_avx512fp16", since = "1.94.0")]`; older constructor/load/store APIs in this chunk remain under `#[unstable(feature = "stdarch_x86_avx512_f16", issue = "127213")]`.

## Risks and Edge Cases

- The chunk contains many `unsafe { transmute(...) }` conversions. These rely on exact layout compatibility between public vector wrappers, SIMD vector types, and integer/float aliases.
- Aligned loads/stores directly dereference cast pointers, so caller alignment and validity requirements are real UB/protection-fault risks.
- Inline assembly scalar load/store wrappers are sensitive to operand-template correctness. In `_mm_mask_load_sh` and `_mm_maskz_load_sh`, the `p = in(reg) mem_addr` operand is provided but the visible template string only names `{dst}` and `{k}`; confirming how `vpl!` incorporates memory operands requires macro context outside this chunk.
- `_mm_mask_store_sh` emits through `vps!("vmovdqu16", "{{{k}}}, {src}")`, so correctness depends on the `vps!` macro supplying the pointer operand and the intended scalar/word store form.
- Mask semantics for complex operations use mask bits per complex pair, not per half lane. This differs from packed real FP16 operations and is easy to misuse when reading wrapper signatures.
- Several scalar complex operations transmute FP16 vectors to `__m128` and use single-precision move helpers. This is intentional lane-copy machinery but depends on bitwise preservation rather than numeric FP32 semantics.
- Some documentation text in the visible range appears inconsistent or typo-prone, for example duplicated "complex = vec.fp16[0] + i * vec.fp16[1" missing a bracket in the 512-bit fcmadd round docs, and repeated "store the result in the lower elements" wording for scalar complex forms.
- Because tests begin after this chunk, functional coverage is not visible here beyond `cfg_attr(test, assert_instr(...))` annotations.

## Unresolved Cross-Chunk References

- The chunk ends at line 5196 inside `_mm_mask3_fcmadd_round_sch`, after `static_assert_rounding!(ROUNDING);`. The function body, return expression, and any following `_mm_maskz_fcmadd_round_sch` or subsequent APIs must be resolved in the next chunk.
- The definitions of imported macros and platform intrinsics such as `vpl!`, `vps!`, `vfmaddcsh_mask`, and `vfcmaddcsh_mask` are outside this file chunk.
- Tests for these APIs start much later in the file, outside this line range, so expected values and regression coverage must be reviewed in later chunks.
- Later uses of the imported `fmaf16` are outside this chunk or absent from the visible range.
