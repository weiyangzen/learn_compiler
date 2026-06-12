# Chunk Research: chunk_10f3d6f43d61_0006

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 25227-30505

## Scope

This chunk is a large AVX-512F/AVX-512VL intrinsic wrapper section. It starts inside the documentation block for `_mm256_mask_shuffle_i32x4`, then defines complete intrinsic families for 128-bit-lane shuffles, extract/insert operations, duplicate-lane operations, unpack high/low operations, casts and zero-extension casts, scalar extraction, broadcasts, blends, align-right operations, integer bitwise operations, and the beginning of AVX-512 16-bit mask-register helpers.

All visible functions are Rust `pub const fn` or one `pub const unsafe fn`, mostly marked with `#[target_feature(enable = "avx512f")]` or `#[target_feature(enable = "avx512f,avx512vl")]`, stabilized under `stdarch_x86_avx512` since `1.89`, and many are const-unstable under `stdarch_const_x86`. The chunk ends at line 30505 in the doc comment for the next `_kortestc_mask16_u8` function; the last complete function in range is `_kortest_mask16_u8`.

## APIs

Major API families visible in this chunk:

- Shuffle wrappers: `_mm256_mask[z]_shuffle_i32x4`; `_mm512/_mm256_shuffle_i64x2` and masked variants; `_mm512/_mm256_shuffle_f32x4`; `_mm512/_mm256_shuffle_f64x2`.
- Extract wrappers: `_mm512/_mm256_extractf32x4_ps`, `_mm512_extracti64x4_epi64`, `_mm512_extractf64x4_pd`, `_mm512/_mm256_extracti32x4_epi32`, plus their mask and maskz forms.
- Duplicate wrappers: `_mm512_moveldup_ps`, `_mm512_movehdup_ps`, `_mm512_movedup_pd`, and 512/256/128-bit masked forms that delegate to existing lower-width SSE/AVX helpers where appropriate.
- Insert wrappers: `_mm512/_mm256_inserti32x4`, `_mm512_inserti64x4`, `_mm512/_mm256_insertf32x4`, `_mm512_insertf64x4`, plus mask and maskz variants.
- Unpack wrappers: high and low unpack families for `epi32`, `epi64`, `ps`, and `pd`, covering 512-bit base forms and 512/256/128-bit masked forms.
- Cast and zero-extension wrappers: `_mm512_castps*`, `_mm512_zextps*`, `_mm512_castpd*`, `_mm512_zextpd*`, `_mm512_castsi*`, `_mm512_zextsi*`, and bit reinterpret casts among `__m512`, `__m512d`, and `__m512i`.
- Scalar extraction: `_mm512_cvtsi512_si32`, `_mm512_cvtss_f32`, `_mm512_cvtsd_f64`.
- Broadcast wrappers: scalar and lane-group broadcasts for `d`, `q`, `ss`, `sd`, `i32x4`, `i64x4`, `f32x4`, and `f64x4`, with many masked forms.
- Blend wrappers: `_mm512/_mm256/_mm_mask_blend_{epi32,epi64,ps,pd}`.
- Align-right wrappers: `_mm512/_mm256/_mm_alignr_epi32` and `_mm512/_mm256/_mm_alignr_epi64`, with mask and maskz variants.
- Bitwise integer wrappers: `and`, `or`, `xor`, and `andnot` families over 32-bit lanes, 64-bit lanes, and full `si512` aliases.
- Mask-register helpers: `_cvtmask16_u32`, `_cvtu32_mask16`, `_kand_mask16`, `_mm512_kand`, `_kor_mask16`, `_mm512_kor`, `_kxor_mask16`, `_mm512_kxor`, `_knot_mask16`, `_mm512_knot`, `_kandn_mask16`, `_mm512_kandn`, `_kxnor_mask16`, `_mm512_kxnor`, and unsafe `_kortest_mask16_u8`.

Most APIs mirror Intel intrinsic names and documents. Masked wrappers consistently use `simd_select_bitmask(k, computed, src)` for writemasks and `simd_select_bitmask(k, computed, ZERO)` for zeromasks.

## Control Flow

The control flow is intentionally shallow and const-friendly:

- Immediate-controlled shuffles, extracts, inserts, and align-right functions validate const immediates with `static_assert_uimm_bits!`, then choose a compile-time `simd_shuffle!` pattern. Some use `match IMM & mask`; align-right functions first reduce the immediate with `%` and then match every possible lane shift.
- Non-masked base functions compute a vector result directly with `simd_shuffle!`, `simd_and`, `simd_or`, `simd_xor`, `simd_extract!`, or `transmute`.
- Mask functions call the corresponding base intrinsic when one exists, convert the result and fallback source to lane vectors with `.as_*x*()`, and select lanes through `simd_select_bitmask`.
- Some 256-bit and 128-bit masked functions rely on lower-width intrinsics defined elsewhere in the file, such as `_mm256_moveldup_ps`, `_mm_moveldup_ps`, `_mm256_unpackhi_epi32`, and `_mm_unpacklo_pd`.
- `andnot` is implemented compositionally as `and(xor(a, all_ones), b)`, using `_mm*_set1_epi32`, `_mm*_set1_epi64x` or related helpers, and the chunk's own bitwise helpers.
- `_kortest_mask16_u8` is the only complete unsafe function in the range. It ORs two masks, writes the "all ones" result to the caller-provided raw pointer, and returns whether the OR result is zero.

There are no loops, heap allocation, panics, or runtime dispatch tables in this chunk. The main branch points are immediate-value matches intended to lower to fixed SIMD instruction forms.

## State And Data Effects

- The vector intrinsics are pure value transformations. They do not mutate memory or global state.
- Writemask functions preserve lanes from `src` where the corresponding mask bit is unset; zeromask functions replace those lanes with typed zero vectors such as `i32x16::ZERO`, `i64x8::ZERO`, `f32x16::ZERO`, or `f64x8::ZERO`.
- Cast functions with "undefined" upper lanes intentionally use undefined-vector helpers such as `_mm_undefined_ps`, `_mm256_undefined_pd`, and `_mm_undefined_si128`; the documented semantics are valid but indeterminate upper bits, not uninitialized Rust memory.
- Zero-extension cast functions fill upper lanes using `_mm_set1_*` or `_mm*_setzero_*` helpers.
- `_kortest_mask16_u8` mutates exactly the memory pointed to by `all_ones` and has the usual raw-pointer safety dependency: the pointer must be valid and writable for `u8`.

## Dependencies

This chunk depends heavily on shared `core_arch` x86 SIMD infrastructure:

- Vector wrapper types and masks: `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, `__m512`, `__m512d`, `__m512i`, `__mmask8`, and `__mmask16`.
- Internal SIMD vector aliases and constants: `i32x4`, `i32x8`, `i32x16`, `i64x2`, `i64x4`, `i64x8`, `f32x4`, `f32x8`, `f32x16`, `f64x2`, `f64x4`, and `f64x8`.
- Compiler intrinsics/macros: `simd_shuffle!`, `simd_select_bitmask`, `simd_and`, `simd_or`, `simd_xor`, `simd_extract!`, `transmute`, `static_assert_uimm_bits!`, and `unreachable_unchecked`.
- Neighbor intrinsics outside this chunk: lower-width base operations, cast helpers, undefined-vector helpers, zero/set helpers, and set1 helpers used by masks, inserts, broadcasts, and `andnot`.
- Test/codegen checking infrastructure through many `#[cfg_attr(test, assert_instr(...))]` annotations.

## Risks And Invariants

- Immediate widths are part of the API contract. Shuffle masks commonly assert 8 bits even when only some low bits are used, while extract/insert immediates assert 1 or 2 bits depending on lane count. Changing these assertions can break compatibility with Intel intrinsic behavior and const generic validation.
- Lane order is the central correctness invariant. Every `simd_shuffle!` index list encodes Intel lane semantics; a single wrong index silently changes vector behavior.
- The chunk contains many comments noting expected instruction mnemonics differ from generated or tested mnemonics, for example `vperm` instead of `vshufi64x2`, `vshuff64x2` instead of `vshuff32x4`, `vextractf32x4`/`vextractf64x4` where integer forms are expected, `vpalignr` instead of `valignd`/`valignq`, and generic `and`/`or`/`xor` for mask operations. These appear intentional in current tests but are fragile if LLVM codegen changes.
- Mask bit width must match the lane count used by `simd_select_bitmask`: 16-lane `i32`/`f32` operations use `__mmask16`, while 8-lane `i64`/`f64` operations use `__mmask8`. Several 128-bit functions still accept `__mmask8`, relying on only the low active lane bits.
- Cast helpers with indeterminate upper lanes must not be treated as zero-extension. This chunk provides separate `_zext*` functions for zeroed upper lanes.
- `unreachable_unchecked()` is safe only because the preceding modulo/mask reduces the immediate into the matched range. Rewriting those reductions would make the unchecked branch safety-sensitive.
- `_kortest_mask16_u8` writes through a raw pointer inside a `const unsafe fn`; callers must uphold pointer validity, and any wrapper must preserve the side effect and return-value convention.

## Unresolved Cross-Chunk References

- The opening documentation for `_mm256_mask_shuffle_i32x4` begins before line 25227, and its unmasked `_mm256_shuffle_i32x4` dependency is defined earlier.
- Many delegated lower-width base intrinsics are outside this range, including `_mm256_moveldup_ps`, `_mm_moveldup_ps`, `_mm256_movehdup_ps`, `_mm_movehdup_ps`, `_mm256_movedup_pd`, `_mm_movedup_pd`, `_mm256_unpack*`, `_mm_unpack*`, `_mm256_broadcast*`, and `_mm_broadcast*`.
- Helper constructors and undefined/zero vectors such as `_mm512_undefined_ps`, `_mm256_undefined_ps`, `_mm_set1_ps`, `_mm256_set1_pd`, `_mm512_setzero_si512`, `_mm_setzero_si128`, `_mm*_set1_epi32`, and `_mm*_set1_epi64x` or related helpers are defined outside this chunk.
- The chunk ends at line 30505 in the doc comment for `_kortestc_mask16_u8`; that function, `_kortestz_mask16_u8`, mask shift helpers, mask load/store helpers, and any following tests are in later chunks.
- Test modules or runtime validation for these intrinsics are not visible in this range, so behavioral coverage and codegen expectations can only be inferred from the inline `assert_instr` attributes.
