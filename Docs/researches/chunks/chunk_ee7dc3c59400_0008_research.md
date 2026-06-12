# Chunk Research: chunk_ee7dc3c59400_0008

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 35615-40576

## Scope

This chunk is a dense block of public x86/x86_64 AVX-512 intrinsic wrappers. It covers masked narrowing conversion stores, aligned and unaligned vector loads/stores, masked scalar loads/stores, masked expand-loads, constructors for `__m512d`, scalar masked arithmetic helpers, scalar approximate/math helpers, scalar rounding/scale helpers, fused multiply-add/subtract variants, and the beginning of scalar rounded arithmetic/max wrappers.

The code is almost entirely leaf wrappers around LLVM/x86 intrinsics, SIMD vector conversions, pointer reads/writes, and local macros. There is no persistent module state in this range.

## API Surface

### Masked narrowing conversion stores, lines 35615-35946

These `pub unsafe fn` wrappers convert wider integer vectors to narrower element widths and store only active lanes selected by a mask:

- `i32 -> i8`: `_mm_mask_cvtsepi32_storeu_epi8`, `_mm512_mask_cvtusepi32_storeu_epi8`, `_mm256_mask_cvtusepi32_storeu_epi8`, `_mm_mask_cvtusepi32_storeu_epi8`.
- `i64 -> i16`: `_mm512/_mm256/_mm_mask_cvtepi64_storeu_epi16`, signed-saturating `_cvtsepi64_storeu_epi16`, and unsigned-saturating `_cvtusepi64_storeu_epi16`.
- `i64 -> i8`: truncating `_cvtepi64_storeu_epi8`, signed-saturating `_cvtsepi64_storeu_epi8`, and unsigned-saturating `_cvtusepi64_storeu_epi8`.
- `i64 -> i32`: truncating `_cvtepi64_storeu_epi32`, signed-saturating `_cvtsepi64_storeu_epi32`, and unsigned-saturating `_cvtusepi64_storeu_epi32`.

They pass raw destination pointers to `vpmov*mem` helper intrinsics, using `mem_addr.cast()` where the helper takes a byte pointer but the public API is typed as `*mut i16` or `*mut i32`. The vector operand is converted with `as_i32x*()` or `as_i64x*()` before lowering.

### Basic load/store wrappers, lines 35957-36403

This section defines const-unstable unaligned and aligned memory operations:

- Unaligned integer stores and loads: `_mm512/_mm256/_mm_storeu_epi32`, `_mm512/_mm256/_mm_loadu_epi64`, `_mm512/_mm256/_mm_storeu_epi64`, `_mm512_loadu_si512`, `_mm512_storeu_si512`.
- Unaligned 512-bit floating loads/stores: `_mm512_loadu_pd`, `_mm512_storeu_pd`, `_mm512_loadu_ps`, `_mm512_storeu_ps`.
- Aligned 512-bit integer loads/stores: `_mm512_load_si512`, `_mm512_store_si512`.
- Aligned integer element aliases for 512/256/128-bit widths: `_mm512/_mm256/_mm_load_epi32`, `_mm512/_mm256/_mm_store_epi32`, `_mm512/_mm256/_mm_load_epi64`, `_mm512/_mm256/_mm_store_epi64`.
- Aligned 512-bit floating loads/stores: `_mm512_load_ps`, `_mm512_store_ps`, `_mm512_load_pd`, `_mm512_store_pd`.

All of these are `pub const unsafe fn` wrappers around `ptr::read`, `ptr::read_unaligned`, `ptr::write`, or `ptr::write_unaligned` after casting the typed pointer to the corresponding SIMD wrapper type. The aligned variants document required alignment and rely on caller safety.

### Masked vector loads, lines 36417-37167

This block exposes masked and zero-masked loads for 512, 256, and 128-bit vectors, both unaligned and aligned:

- Unaligned load families: `_mm512/_mm256/_mm_mask_loadu_epi32`, `_epi64`, `_ps`, `_pd` and corresponding `_maskz_` forms; 128-bit names use `_mm_mask_*`.
- Aligned load families: `_mm512/_mm256/_mm_mask_load_epi32`, `_epi64`, `_ps`, `_pd` and corresponding `_maskz_` forms; 128-bit names use `_mm_mask_*`.

The primary masked variants build an all-ones/all-zero vector mask with `simd_select_bitmask(k, splat(!0), ZERO)`, then call `simd_masked_load!` with `SimdAlign::Unaligned` or `SimdAlign::Vector`. The result vector is converted back with `as_m512i`, `as_m256i`, `as_m128i`, `as_m512`, `as_m256`, `as_m128`, `as_m512d`, `as_m256d`, or `as_m128d`.

The `_maskz_` forms are thin wrappers that call the masked form with the appropriate zero vector, such as `_mm512_setzero_si512`, `_mm256_setzero_si256`, `_mm_setzero_si128`, `_mm512_setzero_ps`, `_mm256_setzero_ps`, `_mm_setzero_ps`, `_mm512_setzero_pd`, `_mm256_setzero_pd`, or `_mm_setzero_pd`.

### Masked scalar loads/stores, lines 37181-37621

Scalar single/double masked loads and stores are implemented manually:

- Loads: `_mm_mask_load_ss`, `_mm_maskz_load_ss`, `_mm_mask_load_sd`, `_mm_maskz_load_sd`.
- Stores: `_mm_mask_store_ss`, `_mm_mask_store_sd`.

The scalar load wrappers construct the result with `simd_extract!`, raw pointer reads, and `simd_insert!`. They only read `mem_addr` if bit 0 of `k` is set. Masked forms preserve the upper lanes and use the source lower lane when inactive; zero-masked forms use zero for the lower lane when inactive. The scalar store wrappers only write when bit 0 of the mask is set, using `ptr::write`.

### Masked vector stores, lines 37268-37590

This section provides masked stores for 512, 256, and 128-bit vectors in unaligned and aligned forms:

- Unaligned store families: `_mm512/_mm256/_mm_mask_storeu_epi32`, `_epi64`, `_ps`, `_pd`; 128-bit forms use `_mm_mask_storeu_*`.
- Aligned store families: `_mm512/_mm256/_mm_mask_store_epi32`, `_epi64`, `_ps`, `_pd`; 128-bit forms use `_mm_mask_store_*`.

Each store constructs a vector lane mask with `simd_select_bitmask(mask, splat(!0), ZERO)` and delegates to `simd_masked_store!` with `SimdAlign::Unaligned` or `SimdAlign::Vector`. The vector argument is projected with `as_i32x*`, `as_i64x*`, `as_f32x*`, or `as_f64x*`.

### Masked expand-load wrappers, lines 37638-37927

This block exposes contiguous active-lane expand-load intrinsics:

- Integer: `_mm512/_mm256/_mm_mask_expandloadu_epi32`, `_epi64`, and 128-bit `_mm_mask_expandloadu_*`, plus `_maskz_` forms.
- Floating point: `_mm512/_mm256/_mm_mask_expandloadu_ps`, `_pd`, and 128-bit `_mm_mask_expandloadu_*`, plus `_maskz_` forms.

Masked variants call the corresponding `expandloadd_*`, `expandloadq_*`, `expandloadps_*`, or `expandloadpd_*` intrinsic and `transmute` the returned vector to the public SIMD wrapper. Zero-masked variants call the masked form with a zero vector.

### Set constructors, lines 37938-37976

`_mm512_setr_pd` builds an `f64x8` in argument order and transmutes it to `__m512d`. `_mm512_set_pd` provides the Intel-order constructor by reversing arguments and delegating to `_mm512_setr_pd`.

### Masked scalar move and arithmetic, lines 37982-38364

The following `pub const fn` wrappers implement masked scalar operations with explicit lane extraction/insertion:

- Move: `_mm_mask_move_ss`, `_mm_maskz_move_ss`, `_mm_mask_move_sd`, `_mm_maskz_move_sd`.
- Basic arithmetic: `_mm_mask/_maskz_add_ss`, `_add_sd`, `_sub_ss`, `_sub_sd`, `_mul_ss`, `_mul_sd`, `_div_ss`, `_div_sd`.

Only bit 0 of `__mmask8` affects these scalar operations. Masked forms initialize the lower result from `src`; zero-masked forms initialize the lower result to `0.0`; active lanes compute from the lower elements of `a` and `b`. Upper lanes are copied from `a` through `simd_insert!(a, 0, result)`.

### Scalar min/max/sqrt/approx/getexp/getmant/roundscale/scalef, lines 38383-39329

This region uses target intrinsics directly rather than manual scalar arithmetic:

- Min/max: `_mm_mask/_maskz_max_ss`, `_max_sd`, `_min_ss`, `_min_sd`.
- Square root: `_mm_mask/_maskz_sqrt_ss`, `_sqrt_sd`.
- Approximate reciprocal/sqrt: `_mm_rsqrt14_ss`, `_mm_mask/_maskz_rsqrt14_ss`, `_mm_rsqrt14_sd`, `_mm_mask/_maskz_rsqrt14_sd`, `_mm_rcp14_ss`, `_mm_mask/_maskz_rcp14_ss`, `_mm_rcp14_sd`, `_mm_mask/_maskz_rcp14_sd`.
- Exponent extraction: `_mm_getexp_ss`, `_mm_mask/_maskz_getexp_ss`, `_mm_getexp_sd`, `_mm_mask/_maskz_getexp_sd`.
- Mantissa normalization: `_mm_getmant_ss`, `_mm_mask/_maskz_getmant_ss`, `_mm_getmant_sd`, `_mm_mask/_maskz_getmant_sd`.
- Round-scale: `_mm_roundscale_ss`, `_mm_mask/_maskz_roundscale_ss`, `_mm_roundscale_sd`, `_mm_mask/_maskz_roundscale_sd`.
- Scale by exponent: `_mm_scalef_ss`, `_mm_mask/_maskz_scalef_ss`, `_mm_scalef_sd`, `_mm_mask/_maskz_scalef_sd`.

These wrappers convert public SIMD wrapper types to lane vectors, call `vmaxss`, `vmaxsd`, `vminss`, `vminsd`, `vsqrtss`, `vsqrtsd`, `vrsqrt14*`, `vrcp14*`, `vgetexp*`, `vgetmant*`, `vrndscale*`, or `vscalef*`, then `transmute` back where needed. Rounding-sensitive calls use `_MM_FROUND_CUR_DIRECTION` unless a const generic controls the immediate. `getmant` combines `SIGN << 2 | NORM` after validating immediate widths.

### Fused multiply-add/subtract scalar forms, lines 39349-39851

This section defines const implementations for scalar FMA-style masks:

- `fmadd`: `_mm_mask_fmadd_ss`, `_mm_maskz_fmadd_ss`, `_mm_mask3_fmadd_ss`, and double versions.
- `fmsub`: `_mm_mask_fmsub_ss`, `_mm_maskz_fmsub_ss`, `_mm_mask3_fmsub_ss`, and double versions.
- `fnmadd`: `_mm_mask_fnmadd_ss`, `_mm_maskz_fnmadd_ss`, `_mm_mask3_fnmadd_ss`, and double versions.
- `fnmsub`: `_mm_mask_fnmsub_ss`, `_mm_maskz_fnmsub_ss`, `_mm_mask3_fnmsub_ss`, and double versions.

Because these are `const fn`, they implement the scalar result manually with `simd_extract!`, sign negation, `fmaf32`/`fmaf64`, and `simd_insert!`. Mask semantics vary by Intel intrinsic form: regular `_mask_` forms generally preserve `a` in inactive lane 0, `_maskz_` forms use zero in inactive lane 0, and `_mask3_` forms preserve `c` in inactive lane 0 and copy upper lanes from `c`.

### Rounded scalar arithmetic and max start, lines 39868-40576

The final part of the chunk provides const-generic rounded scalar arithmetic:

- Add: `_mm_add_round_ss`, `_mm_mask/_maskz_add_round_ss`, `_mm_add_round_sd`, `_mm_mask/_maskz_add_round_sd`.
- Subtract: `_mm_sub_round_ss`, `_mm_mask/_maskz_sub_round_ss`, `_mm_sub_round_sd`, `_mm_mask/_maskz_sub_round_sd`.
- Multiply: `_mm_mul_round_ss`, `_mm_mask/_maskz_mul_round_ss`, `_mm_mul_round_sd`, `_mm_mask/_maskz_mul_round_sd`.
- Divide: `_mm_div_round_ss`, `_mm_mask/_maskz_div_round_ss`, `_mm_div_round_sd`, `_mm_mask/_maskz_div_round_sd`.
- Max begins with `_mm_max_round_ss`, `_mm_mask_max_round_ss`, `_mm_maskz_max_round_ss`, and the start of `_mm_max_round_sd`.

Every rounded arithmetic wrapper validates the const generic with `static_assert_rounding!(ROUNDING)`, then calls the matching `vaddss`, `vaddsd`, `vsubss`, `vsubsd`, `vmulss`, `vmulsd`, `vdivss`, or `vdivsd` intrinsic. The rounded max wrappers validate `SAE` with `static_assert_sae!(SAE)` and call `vmaxss` or `vmaxsd`. The `_maskz_` variants pass a zero vector source, while unmasked variants pass a zero vector and full scalar lane mask `0b1`.

## Control Flow

Control flow is intentionally simple and local:

- Most wrappers are single-call adapters that convert public SIMD wrapper types to internal lane vectors, call a lowering intrinsic or macro, then return or store.
- Masked vector loads/stores are branch-free at Rust source level; lane selection is encoded through `simd_select_bitmask` and `simd_masked_load!`/`simd_masked_store!`.
- Scalar masked load/store and const scalar arithmetic wrappers use a single `if (k & 0b00000001) != 0` branch, since only the low scalar lane is affected.
- Zero-masked wrappers often delegate to their masked counterparts with a zero vector, reducing duplicate control flow.
- Const-generic immediate wrappers validate immediates before lowering to target intrinsics.

## State and Safety Model

There is no owned mutable state or caching in this chunk. State is entirely in arguments and memory pointed to by raw pointers.

Safety obligations are pushed to callers for all `unsafe fn` and `const unsafe fn` APIs:

- Raw pointers must be valid for the element count and access type implied by the intrinsic.
- Store destinations must be writable for active masked lanes.
- Load sources must be readable for active masked lanes. For regular masked vector load intrinsics, hardware semantics determine whether inactive lanes suppress memory faults; the Rust wrapper delegates that behavior through masked load intrinsics/macros.
- Aligned load/store APIs require documented alignment: 64-byte for 512-bit operations, 32-byte for 256-bit operations, and 16-byte for 128-bit operations.
- `#[target_feature(enable = "avx512f")]` or `#[target_feature(enable = "avx512f,avx512vl")]` gates CPU feature requirements. The public API relies on callers using these functions only in valid target-feature contexts.

## Dependencies

Visible dependencies in this chunk include:

- SIMD wrapper types and masks: `__m512i`, `__m256i`, `__m128i`, `__m512`, `__m256`, `__m128`, `__m512d`, `__m256d`, `__m128d`, `__mmask8`, `__mmask16`.
- Internal vector types: `i32x16`, `i32x8`, `i32x4`, `i64x8`, `i64x4`, `i64x2`, `f32x16`, `f32x8`, `f32x4`, `f64x8`, `f64x4`, `f64x2`.
- Conversion methods such as `as_i32x16`, `as_i64x8`, `as_f32x4`, `as_m512i`, and related width/type variants.
- Pointer operations from `ptr`: `read`, `read_unaligned`, `write`, `write_unaligned`.
- Macros/helpers: `simd_select_bitmask`, `simd_masked_load!`, `simd_masked_store!`, `simd_extract!`, `simd_insert!`, `static_assert_uimm_bits!`, `static_assert_rounding!`, `static_assert_sae!`.
- Zero constructors: `_mm512_setzero_si512`, `_mm256_setzero_si256`, `_mm_setzero_si128`, `_mm512_setzero_ps`, `_mm256_setzero_ps`, `_mm_setzero_ps`, `_mm512_setzero_pd`, `_mm256_setzero_pd`, `_mm_setzero_pd`.
- Lowering intrinsics declared outside this chunk, including `vpmov*mem`, `expandload*`, `vadd*`, `vsub*`, `vmul*`, `vdiv*`, `vmax*`, `vmin*`, `vsqrt*`, `vrsqrt14*`, `vrcp14*`, `vgetexp*`, `vgetmant*`, `vrndscale*`, and `vscalef*`.
- `fmaf32` and `fmaf64` imported from `core::intrinsics` near the top of the file, used by the const FMA-style wrappers.
- Attribute/test infrastructure: `#[stable(...)]`, `#[rustc_const_unstable(...)]`, `#[rustc_legacy_const_generics(...)]`, and `#[cfg_attr(test, assert_instr(...))]`.

## Risks and Edge Cases

- Pointer alignment is a caller obligation for aligned APIs. The wrappers use plain `ptr::read`/`ptr::write` after casting to wide vector types; misuse can produce undefined behavior or hardware faults.
- Pointer casts for narrowing stores route `*mut i16`/`*mut i32` through helpers that accept `*mut i8`. Correctness depends on the external `vpmov*mem` declarations matching the expected byte-level memory layout.
- Mask width must match element count. Many 128-bit scalar or two-lane functions still accept `__mmask8`; only low bits are meaningful. For scalar functions, only bit 0 affects computation.
- The manual const scalar arithmetic wrappers use Rust scalar `+`, `-`, `*`, `/`, and `fmaf32`/`fmaf64`. These must continue to match Intel scalar intrinsic semantics for NaN, signed zero, exception, and rounding behavior in const contexts.
- Several `assert_instr` annotations include comments that the generated instruction should be a different mnemonic, for example aligned integer loads/stores asserting `vmovaps` while comments say `vmovdqa32`, `vmovdqa64`, or `vmovapd`. These are test-codegen risks rather than runtime behavior in this chunk.
- The chunk boundary cuts into `_mm_max_round_sd` at line 40573. Its body and following rounded max/min/sqrt/etc. APIs are not visible here, so this report cannot verify completion or symmetry of that family.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of the preceding signed `i32 -> i8` narrowing store family. `_mm512_mask_cvtsepi32_storeu_epi8` and `_mm256_mask_cvtsepi32_storeu_epi8` are likely immediately before line 35615 but are outside this chunk.
- All `vpmov*mem` helper declarations are outside this chunk, found later in the file in the target intrinsic declaration area. Their signatures and exact LLVM mapping must be validated there.
- The `expandload*` helper declarations are outside this chunk, also later in the file. This chunk only shows their use.
- The definitions of `simd_masked_load!`, `simd_masked_store!`, `simd_select_bitmask`, `simd_extract!`, `simd_insert!`, `static_assert_rounding!`, `static_assert_sae!`, and `static_assert_uimm_bits!` are outside this chunk.
- Type definitions and conversion methods for `__m*` wrappers and lane-vector types are outside this chunk.
- The rounded max family continues beyond line 40576. The final implementation of `_mm_max_round_sd` and any subsequent rounded max/min APIs must be covered by the next chunk.
