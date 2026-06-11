## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512satcvtds-builtins.c`
- Purpose: CodeGen coverage for AVX10.2 512-bit truncating saturating conversions from `__m512d`/`__m512` to signed and unsigned 32-bit integer vectors, including masked, zero-masked, and explicit-rounding entry points.
- Important symbols: `_mm512_cvtts_pd_epi32`, `_mm512_cvtts_pd_epu32`, `_mm512_cvtts_ps_epi32`, `_mm512_cvtts_ps_epu32`, plus `_mask`, `_maskz`, and `_round*` forms. Checked LLVM intrinsics are `@llvm.x86.avx10.mask.vcvttpd2dqs.round.512`, `...vcvttpd2udqs.round.512`, `...vcvttps2dqs.round.512`, and `...vcvttps2udqs.round.512`.
- Configuration/deps: `clang_cc1`, `-ffreestanding`, `-flax-vector-conversions=none`, `-target-feature +avx10.2`, both `i386` and `x86_64`; depends on `<immintrin.h>` and vector typedefs there.
- Integration role: verifies Clang header builtins and semantic builtin lowering for the 512-bit AVX10.2 saturating/truncating convert family on both 32-bit and 64-bit x86 frontends.
- Risks: checks mostly assert intrinsic selection, not exact mask merge/zeroing IR shape or rounding immediate encoding; trailing `X64`/`X86` checks are placeholders and add no real ABI-specific validation.
- Study notes: both “plain” and `_round*` forms intentionally converge on the same `.round.512` LLVM intrinsics, with `_MM_FROUND_NO_EXC` carrying the explicit rounding-control path.

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2bf16-builtins.c`
- Purpose: broad AVX10.2 BF16 builtin coverage for construction, casts, loads/stores, lane moves, arithmetic, comparisons, classification, transcendental-ish helpers, and FMA families, with some `constexpr` validation.
- Important symbols/configuration:
  - Constructors/casts: `_mm*_setzero_pbh`, `_mm*_set*_pbh`, `_mm*_cast*`, `_mm256_castbf16128_pbh256`, `_mm256_zextbf16128_pbh256`.
  - Memory/moves: `_mm*_load*_pbh`, `_mm*_store*_pbh`, `_mm_move_sbh`, `_mm_mask*_move_sbh`.
  - Data ops: `_mm*_add/sub/mul/div/max/min_pbh`, `_mm*_permutex*`, `_mm*_cmp*_mask`, `_mm*_fpclass_pbh_mask`.
  - Math helpers: `_mm*_scalef/rcp/getexp/rsqrt/reduce/roundscale/getmant/sqrt_pbh`, `_mm*_fmadd/fmsub/fnmadd/fnmsub_pbh`.
  - Constexpr harness: `TEST_CONSTEXPR(...)` via `"builtin_test_helpers.h"`.
- Dependencies: `<immintrin.h>` plus `"builtin_test_helpers.h"`. Run lines cover `x86_64` and `i386`, `-Werror`, and repeat with `-fexperimental-new-constant-interpreter`.
- Integration role: this is effectively a header-to-IR contract test for BF16 vector APIs. It proves whether builtins lower to generic IR (`fadd`, `fcmp`, `llvm.sqrt`, `llvm.fma`) or AVX10-specific intrinsics (`vmaxbf16`, `fpclass`, `scalef`, `getmant`, etc.), and also checks compile-time evaluability for selected wrappers.
- Risks: coverage is very wide but shallow per builtin; many checks only look for a representative IR opcode or intrinsic name, not full semantics. Mask behavior is sometimes verified via `select`, sometimes only indirectly. The file is 128/256-bit focused; no 512-bit BF16 coverage appears here.
- Study notes: `__m128bh`/`__m256bh` are represented as `<8 x bfloat>` / `<16 x bfloat>`. Simple arithmetic lowers to ordinary LLVM BF16 vector ops, while compare predicate tests explicitly document how `_CMP_*` immediates map to `fcmp` conditions.

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2convert-builtins.c`
- Purpose: CodeGen tests for AVX10.2 low-precision conversion builtins involving FP32/FP16 plus BF8/HF8 and “bias”/signed variants, across 128-bit and 256-bit forms.
- Important symbols:
  - FP32 to FP16 pair-pack: `_mm*_cvtx2ps_ph` -> `@llvm.x86.avx10.mask.vcvt2ps2phx.{128,256}`.
  - Bias-based conversions: `_mm*_cvtbiasph_bf8/hf8`, `_mm*_cvts_biasph_bf8/hf8` -> `vcvtbiasph2*`.
  - Pairwise FP16 to BF8/HF8: `_mm*_cvt2ph_bf8/hf8`, `_mm*_cvts_2ph_bf8/hf8` -> `vcvt2ph2*`.
  - Reverse conversions: `_mm*_cvthf8_ph`, `_mm*_cvtph_bf8/hf8`, `_mm*_cvts_ph_bf8/hf8`.
  - BF8 to FP16 fallback: `_mm*_cvtbf8_ph` uses sign-extension plus `pslli.w`, not a dedicated AVX10 intrinsic.
- Configuration/deps: `-ffreestanding`, `-flax-vector-conversions=none`, `-target-feature +avx10.2`, both `x86_64` and `i386`, `-Werror`; depends on `<immintrin.h>`.
- Integration role: validates new low-precision frontend builtin APIs and the exact backend entry point names selected for each packed conversion family.
- Risks: mask semantics are only explicitly checked for some forms via `select`; immediate/rounding behavior is not exercised. The BF8-to-half lowering is implementation-shaped and could be brittle if Clang later uses a different IR expansion.
- Study notes: return/storage types make packing explicit: many BF8/HF8 conversions return integer vectors (`__m128i`/`__m256i`) because the 8-bit float encodings are transported as bytes, not native LLVM FP element types.

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2minmax-builtins.c`
- Purpose: CodeGen coverage for the AVX10.2 `minmax` builtin family across BF16, FP16, FP32, FP64, and scalar low-lane forms with optional rounding control.
- Important symbols: `_mm*_minmax_pbh/pd/ph/ps`, `_mm*_mask*_minmax_*`, scalar `_mm_minmax_sd/sh/ss` and `_round_*` variants. Checked intrinsics include `@llvm.x86.avx10.vminmaxbf16*` and `@llvm.x86.avx10.mask.vminmax{pd,ph,ps,sd,sh,ss}*`.
- Configuration/deps: same `clang_cc1` AVX10.2 freestanding setup for `x86_64` and `i386`; depends on `<immintrin.h>`. All tests pass immediate control `127`; round forms pass `_MM_FROUND_NO_EXC`.
- Integration role: ensures Clang’s AVX10.2 headers wire the full type/width matrix to the corresponding LLVM intrinsics, including scalar-rounding entry points.
- Risks: some masked cases verify `select`/zeroing explicitly, but many only check that the right intrinsic is called. The meaning of the control immediate `127` is not validated here, only its acceptability and lowering path.
- Study notes: scalar `sd`/`sh`/`ss` forms still use vector-typed operands/results, matching Intel scalar-lane semantics where upper lanes are preserved or merged through the builtin wrapper.

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2ni-builtins.c`
- Purpose: tests AVX10.2 “neural/NI” builtin exposure, mixing genuinely new FP16 dot-product forms with AVX10.2 mask wrappers around older SSE4.1/AVX2 VNNI-style integer intrinsics.
- Important symbols:
  - FP16 VNNI: `_mm*_dpph_ps` -> `@llvm.x86.avx10.vdpphps.{128,256}` with mask/zero-mask `select`.
  - VMPSADBW: `_mm*_mpsadbw_epu8` -> `@llvm.x86.sse41.mpsadbw` / `@llvm.x86.avx2.mpsadbw`.
  - INT8 dot products: `_dpbssd`, `_dpbssds`, `_dpbsud`, `_dpbsuds`, `_dpbuud`, `_dpbuuds` -> AVX2 `vpdp*` intrinsics.
  - INT16 dot products: `_dpwsud`, `_dpwsuds`, `_dpwusd`, `_dpwusds`, `_dpwuud`, `_dpwuuds` -> AVX2 `vpdpw*` intrinsics.
- Dependencies/config: `<immintrin.h>`, `-target-feature +avx10.2`, both `x86_64` and `i686`.
- Integration role: documents that AVX10.2 frontend support often reuses existing LLVM intrinsics for underlying math, while Clang contributes the new masked wrapper surface.
- Risks: naming can be misleading because many tests validate AVX2/SSE intrinsics rather than new AVX10-specific backend ops. Unmasked integer VNNI forms are mostly absent, and there is no 512-bit coverage.
- Study notes: mask widths track accumulator lanes, not source element count, so dot-product wrappers end in `select <4 x i1>` or `<8 x i1>` even when the multiplicands are byte/word vectors.

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2satcvt-builtins.c`
- Purpose: CodeGen coverage for AVX10.2 saturating narrowing conversions to signed/unsigned 8-bit integers from BF16, FP16, and FP32 inputs, including both normal and truncating (`cvtts`) variants.
- Important symbols:
  - BF16: `_mm*_ipcvts_bf16_epi8/epu8`, `_mm*_ipcvtts_bf16_epi8/epu8` -> `vcvtbf16...` / `vcvttbf16...` intrinsics.
  - FP16: `_mm*_ipcvts_ph_epi8/epu8`, `_mm*_ipcvtts_ph_epi8/epu8` -> `vcvtph2ibs/iubs` and `vcvttph2ibs/iubs`.
  - FP32: `_mm*_ipcvts_ps_epi8/epu8`, `_mm*_ipcvtts_ps_epi8/epu8` -> `vcvtps2ibs/iubs` and `vcvttps2ibs/iubs`.
  - Mask and maskz variants are present for all 128/256-bit families.
- Configuration/deps: freestanding AVX10.2 test on `x86_64` and `i386`; depends on `<immintrin.h>`.
- Integration role: validates that the saturating-convert builtin surface in the headers reaches the right LLVM backend hooks for byte-packing conversions.
- Risks: BF16 masked forms often verify `select` explicitly, but many FP16/FP32 masked tests only check the intrinsic call. The file only covers 8-bit destinations and 128/256-bit widths.
- Study notes: backend naming distinguishes ordinary saturating convert (`vcvt*`) from truncating saturating convert (`vcvtt*`), mirroring the x86 `cvt` vs `cvtt` convention.

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2satcvtds-builtins-x64.c`
- Purpose: x86_64-only coverage for truncating saturating “ds” conversions that either return scalar C integers or produce 64-bit integer vectors not available in the 32-bit ABI.
- Important symbols:
  - Scalar: `_mm_cvtts_roundsd_i32/si32/u32`, `_mm_cvtts_roundss_i32/si32/u32` -> `@llvm.x86.avx10.vcvttsd2sis`, `...vcvttsd2usis`, `...vcvttss2sis`, `...vcvttss2usis`.
  - Vector 64-bit outputs: `_mm/_mm256_cvtts_pd_epi64/epu64`, `_mm/_mm256_cvtts_ps_epi64/epu64`, plus `_mask` and `_maskz` forms -> `vcvttpd2qqs/uqqs` and `vcvttps2qqs/uqqs`.
- Dependencies/config: only `x86_64-unknown-unknown`, `<immintrin.h>`, `<stddef.h>`, AVX10.2 enabled.
- Integration role: complements the 32-bit-safe files by checking the part of the API surface that depends on 64-bit targets and wider integer result lanes.
- Risks: tests mainly ensure the intrinsic names are right; they do not distinguish semantic subtleties between `_i32` and `_si32` wrappers beyond identical lowering. No 512-bit 64-bit-destination coverage appears here.
- Study notes: some 256-bit result forms consume only `__m128` input because four 32-bit FP lanes become four 64-bit integers, filling `__m256i`.

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2satcvtds-builtins.c`
- Purpose: baseline AVX10.2 truncating saturating conversion coverage for 128-bit and 256-bit FP32/FP64 inputs to signed/unsigned 32-bit integer vectors.
- Important symbols: `_mm/_mm256_cvtts_pd_epi32/epu32`, `_mm/_mm256_cvtts_ps_epi32/epu32`, plus `_mask` and `_maskz` variants. Checked intrinsics are `@llvm.x86.avx10.mask.vcvttpd2dqs/udqs.{128,256}` and `@llvm.x86.avx10.mask.vcvttps2dqs/udqs.{128,256}`.
- Configuration/deps: freestanding AVX10.2 test for both `i386` and `x86_64`; depends on `<immintrin.h>` and `<stddef.h>`.
- Integration role: serves as the non-512, non-x64-specialized core test for the AVX10.2 truncating saturating convert-to-dword family, complementing the separate 512-bit and x64-only files.
- Risks: no explicit-rounding forms here, and most masked cases only check that Clang selects the right intrinsic rather than validating merge/zero-mask IR structure.
- Study notes: result type tracks final packed lane width rather than source width: FP64 256-bit conversions still return `__m128i` because four doubles become four 32-bit integers.
