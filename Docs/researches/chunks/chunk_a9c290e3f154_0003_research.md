# Chunk Research: chunk_a9c290e3f154_0003

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512bw.rs`  
Line range: 10303-16107

## Scope

This chunk covers the middle of Rust's `core_arch::x86::avx512bw` intrinsic definitions plus the beginning of the file-local test module. The public API portion starts at `_mm512_shuffle_epi8` and continues through byte-shuffle masks, bit-test masks, mask load/store and mask arithmetic helpers, 16-bit/8-bit narrowing and extension helpers, byte-lane shift/align helpers, and masked narrowing stores. The chunk then declares LLVM-backed extern intrinsics needed by this and earlier sections, opens `mod tests`, and includes a long run of tests for arithmetic, saturation, multiply, min/max, and comparison mask intrinsics.

The line range begins immediately after the preceding chunk's `_mm_maskz_shufflehi_epi16` implementation and ends in the middle of `test_mm256_cmpge_epi8_mask`; it is therefore not a complete Rust module by itself.

## APIs And Exports

Public AVX-512BW/VL wrappers visible in this chunk include these families:

- Byte shuffle APIs: `_mm512_shuffle_epi8`, `_mm512_mask_shuffle_epi8`, `_mm512_maskz_shuffle_epi8`, `_mm256_mask_shuffle_epi8`, `_mm256_maskz_shuffle_epi8`, `_mm_mask_shuffle_epi8`, and `_mm_maskz_shuffle_epi8`. The 512-bit base implementation calls the `vpshufb` LLVM intrinsic, while the 256-bit and 128-bit masked variants reuse lower-width shuffle helpers defined outside this chunk.
- Bit-test and bit-test-not mask APIs for 16-bit and 8-bit lanes: `_mm512_test_epi16_mask`, `_mm512_mask_test_epi16_mask`, `_mm256_test_epi16_mask`, `_mm256_mask_test_epi16_mask`, `_mm_test_epi16_mask`, `_mm_mask_test_epi16_mask`, and the matching `epi8` forms. `testn` variants mirror these names and return masks where `(a & b) == 0`.
- Unsafe mask memory helpers: `_store_mask64`, `_store_mask32`, `_load_mask64`, and `_load_mask32`, implemented with `ptr::write`/`ptr::read` for `__mmask64` and `__mmask32`.
- Sum-of-absolute-differences APIs: `_mm512_sad_epu8` and `dbsad` variants for 512/256/128 widths with unmasked, writemask, and zeromask forms. These use immediate const generics and `static_assert_uimm_bits!(IMM8, 8)`.
- Mask extraction and expansion APIs: `_mm512_movepi16_mask`, `_mm256_movepi16_mask`, `_mm_movepi16_mask`, `_mm512_movepi8_mask`, `_mm256_movepi8_mask`, `_mm_movepi8_mask`, `_mm512_movm_epi16`, `_mm256_movm_epi16`, `_mm_movm_epi16`, `_mm512_movm_epi8`, `_mm256_movm_epi8`, and `_mm_movm_epi8`.
- Scalar mask conversion and mask ALU APIs: `_cvtmask32_u32`, `_cvtu32_mask32`, `_kadd_mask32`, `_kadd_mask64`, `_kand_mask32`, `_kand_mask64`, `_knot_mask32`, `_knot_mask64`, `_kandn_mask32`, `_kandn_mask64`, `_kor_mask32`, `_kor_mask64`, `_kxor_mask32`, `_kxor_mask64`, `_kxnor_mask32`, and `_kxnor_mask64`.
- Mask test APIs: unsafe `_kortest_mask32_u8`, `_kortest_mask64_u8`, `_ktest_mask32_u8`, and `_ktest_mask64_u8`, plus safe predicate helpers `_kortestc_*`, `_kortestz_*`, `_ktestc_*`, and `_ktestz_*`.
- Mask shift and unpack APIs: `_kshiftli_mask32`, `_kshiftli_mask64`, `_kshiftri_mask32`, `_kshiftri_mask64`, `_mm512_kunpackw`, and `_mm512_kunpackd`.
- Narrowing conversions from 16-bit to 8-bit: truncating `_mm512_cvtepi16_epi8`, `_mm256_cvtepi16_epi8`, `_mm_cvtepi16_epi8` and their mask/maskz forms; signed-saturating `_mm512_cvtsepi16_epi8`, `_mm256_cvtsepi16_epi8`, `_mm_cvtsepi16_epi8` and mask/maskz forms; unsigned-saturating `_mm512_cvtusepi16_epi8`, `_mm256_cvtusepi16_epi8`, `_mm_cvtusepi16_epi8` and mask/maskz forms.
- Extending conversions from 8-bit to 16-bit: signed `_mm512_cvtepi8_epi16` and masked 512/256/128 forms; unsigned `_mm512_cvtepu8_epi16` and masked 512/256/128 forms. The unmasked 256-bit/128-bit base helpers are referenced but not defined in this chunk.
- Byte-lane shifts and align: `_mm512_bslli_epi128`, `_mm512_bsrli_epi128`, `_mm512_alignr_epi8`, and masked/maskz `alignr` forms for 512/256/128 widths.
- Unsafe masked stores for 16-to-8 conversion results: `_mm512_mask_cvtsepi16_storeu_epi8`, `_mm256_mask_cvtsepi16_storeu_epi8`, `_mm_mask_cvtsepi16_storeu_epi8`, `_mm512_mask_cvtepi16_storeu_epi8`, `_mm256_mask_cvtepi16_storeu_epi8`, `_mm_mask_cvtepi16_storeu_epi8`, `_mm512_mask_cvtusepi16_storeu_epi8`, `_mm256_mask_cvtusepi16_storeu_epi8`, and `_mm_mask_cvtusepi16_storeu_epi8`.

Most public functions are annotated with `#[inline]`, `#[target_feature(enable = "...")]`, `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]`, and frequently `#[cfg_attr(test, assert_instr(...))]`. Const-capable APIs also carry `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`. Immediate APIs use `#[rustc_legacy_const_generics(...)]` to preserve the established stdarch call shape.

The chunk also declares private `unsafe extern "C"` bindings to LLVM x86 intrinsics: `vpmulhrsw`, `vpmaddwd`, `vpmaddubsw`, `vpsllw`, `vpsrlw`, `vpsraw`, `vpermi2w*`, `vpermw*`, `vpshufb`, `vpsadbw`, `vdbpsadbw*`, `vpmovswb128`, `vpmovuswb128`, `vpmovswbmem`, and `vpmovuswbmem`. Several declarations support APIs defined in earlier chunks, not only this line range.

## Control Flow

The public intrinsic wrappers are mostly straight-line adapters:

1. Convert `__m512i`, `__m256i`, or `__m128i` values into lane vector views such as `i8x64`, `u8x32`, `i16x16`, or `u16x8`.
2. Execute an LLVM intrinsic, a previously defined Rust intrinsic wrapper, a scalar mask operation, or a portable SIMD operation.
3. Merge results with `src` or zero using `simd_select_bitmask` for mask and maskz forms.
4. Return the architectural vector type via `transmute` or `.as_m*` conversion.

The `test` and `testn` wrappers implement AVX-512 test semantics without direct LLVM calls: they compute `and = a & b`, compare `and` to a zero vector, and return the compare mask. Masked versions call the corresponding masked compare helper.

Mask register helpers are scalar expressions over `u32`/`u64` aliases. Addition uses `wrapping_add`; bitwise helpers use native Rust operators; shifts use `unbounded_shl`/`unbounded_shr` so counts at or beyond the mask width produce zero rather than panicking. `_kortest_mask*_u8` and `_ktest_mask*_u8` are unsafe because they write one status byte through a caller-provided pointer.

The conversion helpers have three implementation styles:

- Truncating 16-to-8 conversions use `simd_cast`, with the 128-bit unmasked form first shuffling eight source `i16` lanes into a 16-lane temporary so the result can be represented as `__m128i`.
- Signed/unsigned saturating 512-bit and 256-bit narrowing use `simd_imin`, `simd_imax`, and `simd_cast`. The 128-bit saturating forms use LLVM mask intrinsics `vpmovswb128`/`vpmovuswb128`.
- 8-to-16 extending conversions use `simd_cast` through signed or unsigned lane views, then apply mask selection for masked forms.

The byte-shift implementations are manually expressed with compile-time `simd_shuffle!` masks. `_mm512_bslli_epi128` and `_mm512_bsrli_epi128` build a 64-byte result from zero plus input bytes, respecting independent 128-bit lanes and returning zero for per-lane bytes shifted out. `_mm512_alignr_epi8` has explicit branches for large immediates: `IMM8 >= 32` returns zero, `IMM8 > 16` turns the operation into an align against zero and `a`, and `IMM8 == 16` returns `a`; otherwise a 64-lane shuffle models per-128-bit-lane `vpalignr` behavior. Masked align wrappers then merge that base result.

The test module has conventional test control flow only. Each `#[simd_test]` creates input vectors, calls an intrinsic, constructs an expected vector or mask, and asserts equality through `assert_eq_m*` helpers or const `assert_eq`. The tests visible in this chunk begin with earlier abs/add/saturating/sub/multiply/min/max/comparison APIs whose implementations are outside or partly outside this chunk.

## State And Data Model

There is no persistent runtime state. The data model is the stdarch mapping between Rust types and x86 AVX-512BW architectural semantics:

- `__m512i`, `__m256i`, and `__m128i` are reinterpreted as typed SIMD vectors only long enough to implement lane operations.
- `__mmask64`, `__mmask32`, `__mmask16`, and `__mmask8` are integer masks where bit positions correspond to SIMD lane positions; lane count determines the expected mask width.
- Masked vector APIs follow the x86 convention that a cleared writemask bit copies from `src`, while a cleared zeromask bit produces a zero lane.
- `movepi*_mask` state extraction tests each source lane's sign bit by ANDing with a sign-bit filter and comparing to that filter.
- `movm_epi*` state expansion creates a vector of all-ones lanes for set mask bits and all-zero lanes for clear mask bits. The all-ones constants are written as bitwise ORs of every bit in an 8-bit or 16-bit lane.
- Mask scalar helpers model k-register ALU behavior in ordinary Rust integer arithmetic. The `kortest` helpers treat all-ones as `0xffffffff` for 32-bit masks and `0xffffffff_ffffffff` for 64-bit masks.
- Masked stores translate a lane mask into an all-ones/all-zero vector mask for `simd_masked_store!(SimdAlign::Unaligned, ...)`. For unsigned stores the raw `*mut i8` address is cast to `*mut u8`, but the memory footprint remains bytes.

The `#[cfg(test)] mod tests` section introduces test-only imports from `stdarch_test`, `crate::core_arch::x86::*`, `crate::hint::black_box`, and `crate::mem`. The visible tests do not add production state.

## Dependencies

This chunk depends on earlier and cross-file stdarch infrastructure:

- Vector aliases and architectural types such as `__m512i`, `__m256i`, `__m128i`, `__mmask*`, `i8x64`, `u8x64`, `i16x32`, `u16x32`, and narrower lane-vector aliases.
- Conversion traits or inherent methods such as `.as_i8x64()`, `.as_u8x32()`, `.as_i16x16()`, `.as_m128i()`, `.as_m256i()`, and `.as_m512i()`.
- Portable SIMD compiler intrinsics/macros: `simd_select_bitmask`, `simd_cast`, `simd_shuffle!`, `simd_imin`, `simd_imax`, `simd_splat`, `simd_masked_store!`, `transmute`, and `ptr::{read, write}`.
- Previously defined x86 wrappers referenced here, including `_mm256_shuffle_epi8`, `_mm_shuffle_epi8`, `_mm*_and_*`, `_mm*_setzero_*`, `_mm*_cmp*_*_mask`, `_mm256_cvtepi8_epi16`, `_mm_cvtepi8_epi16`, `_mm256_cvtepu8_epi16`, `_mm_cvtepu8_epi16`, `_mm256_alignr_epi8`, and `_mm_alignr_epi8`.
- Local LLVM intrinsic declarations in this chunk, several of which are used by functions defined before line 10303.
- Test helpers and macros outside this slice: `#[simd_test]`, `assert_eq_m512i`, `assert_eq_m256i`, `assert_eq_m128i`, and the public intrinsics being tested.

All production APIs require the declared target features. Full-width 512-bit APIs use `avx512bw`; 256-bit and 128-bit AVX-512VL forms use `avx512bw,avx512vl`.

## Risks And Fragility

- The chunk contains many width-specialized variants whose signatures differ only by vector width and mask width. A copy/paste mismatch between `__mmask64`/`__mmask32`/`__mmask16`/`__mmask8` or between lane vector types would compile poorly or silently select the wrong lanes.
- Some `#[cfg_attr(test, assert_instr(...))]` annotations intentionally name a more general instruction than the ideal k-register instruction. For example mask load/store helpers assert `mov` with comments saying they should be `kmov*`, and 128/256 `movepi8_mask` asserts `vpmovmskb` even though the conceptual instruction is `vpmovb2m`. These are deliberate codegen-test accommodations and should not be "fixed" without checking test-shim behavior.
- Unsafe pointer APIs rely on caller validity and alignment rules appropriate to `ptr::read`/`ptr::write` or byte stores. The masked store APIs write only active byte lanes, but still require a valid destination for every lane the mask enables.
- The 128-bit narrowing helpers are subtle because Intel intrinsics return a 128-bit register while only the low 8 or 16 byte lanes are meaningful. The code preserves or zeros high lanes differently depending on truncating vs saturating wrappers; changes here can affect observable high-lane contents in `__m128i`.
- `_mm512_alignr_epi8` handles `IMM8 > 16`, `IMM8 == 16`, and `IMM8 >= 32` manually. Off-by-one mistakes in these branches or in the per-lane shuffle mask would break compatibility with `vpalignr`'s per-128-bit-lane semantics.
- The LLVM `extern "C"` names are stringly linked to backend intrinsics. Renaming or type-changing them can cause backend lowering failures or incorrect instruction selection far from this chunk.
- The test range validates many earlier arithmetic APIs, but the requested chunk ends mid-test-family. A merged report should avoid treating this chunk's tests as complete coverage for comparison intrinsics.

## Unresolved Cross-Chunk References

- The preceding chunk defines the tail of the shufflehi family and many APIs tested in this chunk, including abs/add/sub/saturating/multiply/min/max/comparison variants. Whole-file research must connect these tests to their implementations.
- The requested range begins after the file's imports, type aliases, helper definitions, and many public intrinsics. Those earlier definitions are needed to explain where `simd_select_bitmask`, vector aliases, assertion helpers, and lower-width base intrinsics come from.
- The line range ends while `test_mm256_cmpge_epi8_mask` is open or just beginning, so subsequent comparison tests and the closing of `mod tests` are in later chunks.
- The extern declarations in lines 12769-12822 include intrinsics used by APIs outside this slice, such as multiply/add/permute/shift wrappers from earlier chunks. The merged per-file report should map each declaration to all users across chunks.
- Some referenced unmasked AVX2/SSE conversion and align helpers (`_mm256_cvtepi8_epi16`, `_mm_cvtepu8_epi16`, `_mm_alignr_epi8`, etc.) are defined elsewhere in this file or neighboring architecture modules, so exact delegation boundaries require cross-chunk and cross-file review.
- This worker output intentionally does not update checklist or manifest state; reconciliation belongs to the main research workflow.
