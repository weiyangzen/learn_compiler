# Chunk Research: chunk_cdd9786b930f_0001

Source: `sources/rust/library/stdarch/crates/core_arch/src/x86_64/avx512f.rs`
Line range: 1-6778

## Scope

This chunk contains the opening imports, a compact set of exported AVX-512F x86_64 scalar 64-bit conversion intrinsics, their LLVM intrinsic declarations, and the first large portion of the file-local `#[cfg(test)] mod tests`. The implementation code in this span is concentrated in lines 1-557; lines 559-6778 are tests for many AVX-512F and AVX-512VL intrinsic families, including APIs whose definitions are outside this chunk.

## APIs And Symbols

### Public conversion APIs defined in this chunk

All public functions here are `#[target_feature(enable = "avx512f")]`, stable under `stdarch_x86_avx512` since 1.89, and have `#[cfg_attr(test, assert_instr(...))]` instruction checks.

- Scalar floating-point to signed 64-bit integer conversions:
  `_mm_cvtsd_i64`, `_mm_cvtss_i64`, `_mm_cvttsd_i64`, `_mm_cvttss_i64`, plus rounded aliases `_mm_cvt_roundsd_si64`, `_mm_cvt_roundsd_i64`, `_mm_cvt_roundss_si64`, `_mm_cvt_roundss_i64`, `_mm_cvtt_roundsd_si64`, `_mm_cvtt_roundsd_i64`, `_mm_cvtt_roundss_i64`, `_mm_cvtt_roundss_si64`.
- Scalar floating-point to unsigned 64-bit integer conversions:
  `_mm_cvtss_u64`, `_mm_cvtsd_u64`, `_mm_cvttsd_u64`, `_mm_cvttss_u64`, plus rounded/truncating forms `_mm_cvt_roundsd_u64`, `_mm_cvt_roundss_u64`, `_mm_cvtt_roundsd_u64`, `_mm_cvtt_roundss_u64`.
- Signed/unsigned 64-bit integer to scalar floating-point insertion:
  `_mm_cvti64_ss`, `_mm_cvti64_sd`, `_mm_cvtu64_ss`, `_mm_cvtu64_sd`, plus explicit-rounding forms `_mm_cvt_roundi64_sd`, `_mm_cvt_roundsi64_sd`, `_mm_cvt_roundi64_ss`, `_mm_cvt_roundsi64_ss`, `_mm_cvt_roundu64_sd`, `_mm_cvt_roundu64_ss`.

### Private LLVM bindings

Lines 529-557 declare `unsafe extern "C"` bindings with `#[allow(improper_ctypes)]` for the LLVM AVX-512 conversion intrinsics:

- `llvm.x86.avx512.vcvtss2si64`, `vcvtss2usi64`, `vcvtsd2si64`, `vcvtsd2usi64`.
- `llvm.x86.avx512.cvtsi2ss64`, `cvtsi2sd64`, `cvtusi642ss`, `cvtusi642sd`.
- `llvm.x86.avx512.cvttss2si64`, `cvttss2usi64`, `cvttsd2si64`, `cvttsd2usi64`.

These are used only inside safe public wrappers in this chunk.

### Test-only APIs exercised in this chunk

The test module starts at line 559 and exercises a broad AVX-512F surface. The tested API groups include:

- 64-bit integer and double-precision absolute value, masked move, add/sub, multiply, divide, min/max, and sqrt families.
- FMA double-precision families: `fmadd`, `fmsub`, `fmaddsub`, `fmsubadd`, `fnmadd`, `fnmsub`, with normal, `mask`, `maskz`, and `mask3` variants.
- Approximation and floating-point transform families: `rcp14`, `rsqrt14`, `getexp`, `roundscale`, `scalef`, `fixupimm`, `getmant`, and their rounded 512-bit forms.
- Ternary logic on 64-bit integer lanes.
- Floating-point and integer conversion families between packed `pd`, `ps`, `epi8/16/32/64`, and `epu8/16/32/64`, including saturating signed/unsigned narrowing variants.
- 512-bit constructors: `_mm512_setzero_pd`, `_mm512_set1_epi64`, `_mm512_set1_pd`, `_mm512_set4_epi64`, `_mm512_set4_pd`, `_mm512_setr4_epi64`, `_mm512_setr4_pd`.
- Double-precision comparison mask families: named comparisons such as `cmplt`, `cmpnlt`, `cmple`, `cmpnle`, `cmpeq`, `cmpneq`, generic `_mm*_cmp_pd_mask`, rounded compare forms, ordered/unordered NaN comparisons, and unsigned 64-bit `<`/`>` mask comparisons near the chunk boundary.

## Control Flow

The public wrappers are straight-line functions. Most conversion wrappers:

- Convert public vector newtypes to internal SIMD vectors with `.as_f32x4()` or `.as_f64x2()`.
- Validate const generic immediates with `static_assert_rounding!(ROUNDING)` or `static_assert_sae!(SAE)` where applicable.
- Call a single LLVM intrinsic.
- `transmute` intrinsic vector results back to public `__m128`/`__m128d` wrappers when the intrinsic returns `f32x4`/`f64x2`.

Four integer-to-floating scalar insertion wrappers are `pub const fn` and avoid LLVM calls: they cast `i64`/`u64` to `f32`/`f64` and insert lane 0 using `simd_insert!`, preserving the other source lanes.

The test control flow is simple and repetitive:

- Construct source vectors and expected vectors with `_mm*set*` helpers.
- Call one intrinsic under `#[simd_test(enable = "...")]`.
- Check full vector equality with `assert_eq_m512*`, `assert_eq_m256*`, `assert_eq_m128*`, or mask equality with `assert_eq!`.
- For mask variants, tests usually cover a zero mask preserving `src` or producing zeros, and an all/partial mask selecting active lanes.

## State And Data

There is no persistent runtime state in the implementation. State is limited to local vectors, masks, scalar inputs, and immediate const generics.

Important data conventions visible in tests:

- Masks are integer bitfields where low bits correspond to active low lanes; expected masks are written as binary literals.
- `mask` variants preserve `src` in inactive lanes; `maskz` variants zero inactive lanes; `mask3` variants use the third operand as the inactive-lane source.
- Several tests intentionally use overflow and boundary values (`i64::MIN`, `i64::MAX`, `u64::MAX as i64`, infinities, NaNs) to lock down wrapping, saturation, unordered comparison, and FP exception-adjacent behavior.
- Rounding and SAE behavior is encoded through const immediates such as `_MM_FROUND_CUR_DIRECTION`, `_MM_FROUND_TO_NEAREST_INT | _MM_FROUND_NO_EXC`, `_CMP_LT_OQ`, `_MM_MANT_NORM_1_2`, and `_MM_MANT_SIGN_SRC`.

## Dependencies

Implementation dependencies:

- `crate::core_arch::{simd::*, x86::*, x86_64::*}` for SIMD vector types, public intrinsic types, helper macros, constants, and already-defined x86/x86_64 intrinsics.
- `crate::mem::transmute` for converting internal SIMD vector return values to public vector newtypes.
- LLVM x86 AVX-512 intrinsic symbols declared in the local extern block.
- `static_assert_rounding!`, `static_assert_sae!`, and `simd_insert!` macros from imported architecture support modules.

Test dependencies:

- `stdarch_test::assert_instr` for instruction checking on public wrappers.
- `stdarch_test::simd_test` for target-feature-gated tests.
- `crate::core_arch::assert_eq_const as assert_eq` and vector equality helpers such as `assert_eq_m512d`, `assert_eq_m512i`, `assert_eq_m256d`, `assert_eq_m256i`, `assert_eq_m128d`, and `assert_eq_m128i`.
- Many AVX-512F/AVX-512VL intrinsic definitions exercised by tests are not defined in this chunk; they must come from earlier/later generated sections or included modules in the same `core_arch` tree.

## Risks And Invariants

- The `unsafe extern "C"` LLVM bindings are signature-sensitive. A mismatch in vector type, scalar type, or immediate semantics would compile but lower incorrectly.
- The rounded conversion wrappers rely on compile-time immediate validation. Any gap in `static_assert_rounding!` or `static_assert_sae!` would expose invalid LLVM/immediate combinations.
- `_mm_cvti64_*` and `_mm_cvtu64_*` const wrappers implement conversion via Rust casts plus lane insertion, not via the LLVM intrinsic path. This is intentionally const-friendly but must keep matching hardware conversion and lane-preservation semantics.
- `_mm_cvt_roundi64_*` and `_mm_cvt_roundsi64_*` are duplicate aliases over the same signed conversion intrinsics; consistency matters for Intel intrinsic compatibility.
- Several tests compare exact floating-point approximation outputs for `rcp14`/`rsqrt14`. These expected values are tightly coupled to target lowering and may be brittle across backend changes.
- Tests use NaNs and unordered comparison masks, so predicate constants and lane ordering must remain exact.
- The test module imports `black_box`, but no use is visible in this chunk. It may be used later in the same module outside this range.

## Unresolved Cross-Chunk References

- The file-level implementation for most APIs tested after line 559 is outside this chunk. This span should be merged with neighboring chunks to connect tests to their actual definitions.
- The `mod tests` block remains open at line 6778 and continues in the next chunk.
- The requested range ends inside `test_mm512_mask_cmpgt_epu64_mask`: lines 6775-6778 include only the test header and setup. The actual call and assertion are on following lines outside this chunk.
- Follow-on tests for `_mm256_cmpgt_epu64_mask`, `_mm256_mask_cmpgt_epu64_mask`, `_mm_cmpgt_epu64_mask`, and `_mm_mask_cmpgt_epu64_mask` begin after the boundary and are not covered here except as likely continuations of the unsigned 64-bit comparison group.
