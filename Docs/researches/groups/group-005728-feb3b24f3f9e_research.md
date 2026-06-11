## `sources/llvm-project/clang/test/CodeGen/X86/avx512ifma-builtins.c`
- Purpose: CodeGen and `constexpr` regression test for AVX-512 IFMA 512-bit integer fused multiply-add intrinsics on 52-bit limbs.
- Configuration: `clang_cc1` runs in C and C++, on `x86_64` and `i386` Darwin triples, with `+avx512ifma`; each run is duplicated with `-fexperimental-new-constant-interpreter`.
- Important symbols: wrappers for `_mm512_madd52hi_epu64`, `_mm512_madd52lo_epu64`, plus `_mask_` and `_maskz_` forms. `CHECK` lines require lowering to `@llvm.x86.avx512.vpmadd52h.uq.512` / `...vpmadd52l.uq.512` and mask handling via `select`.
- Dependencies: `<immintrin.h>` supplies the intrinsics and vector types; `builtin_test_helpers.h` supplies `TEST_CONSTEXPR` and match helpers such as `match_v8di`.
- Integration role: validates both header surface and Clang builtin lowering for 512-bit IFMA, and separately validates compile-time interpreter semantics for lane-wise arithmetic and masking.
- Risks: test coverage is value-specific and only exercises a few masks (`0x00`, `0xFF`) and edge operands around `0xFFFFFFFFFFFFF`; it assumes helper macros correctly detect vector equality. No negative tests for missing target features or non-constant immediates because these intrinsics do not use immediates.
- Study notes: `madd52hi` cases focus on upper 52-bit contribution behavior, while `madd52lo` cases focus on low-part accumulation and wrap-style edge cases. The constant-eval checks are as important as the IR checks here.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512ifmavl-builtins.c`
- Purpose: Same IFMA coverage as above, but for AVX-512VL 128-bit and 256-bit forms.
- Configuration: requires both `+avx512ifma` and `+avx512vl`; tested in C/C++, 32/64-bit Darwin, with and without the experimental constant interpreter.
- Important symbols: `_mm_madd52{hi,lo}_epu64`, `_mm256_madd52{hi,lo}_epu64`, and masked/maskz variants. Expected LLVM intrinsics are the `128` and `256` forms of `vpmadd52h/l.uq`.
- Dependencies: `<immintrin.h>` and `builtin_test_helpers.h`; mask types vary by lane width but stay in `__mmask8`.
- Integration role: proves Clang maps VL IFMA intrinsics to the correct narrower LLVM intrinsics and preserves lane masks through `select`.
- Risks: only a subset of masks is exercised (`0x0`, `0x2`, `0xA`, `0xF`, `0x5`), so full lane-mask decoding is not exhaustively covered. Numeric examples are compact but not comprehensive for carry/overflow corner cases.
- Study notes: the file is structured as paired 128-bit and 256-bit tests for high and low forms, then their masked variants. Good reference for how VL intrinsics reuse the same semantic model as the 512-bit IFMA tests.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vbmi-builtins.c`
- Purpose: CodeGen and `constexpr` tests for AVX-512 VBMI byte-oriented permutation and multishift intrinsics at 512-bit width.
- Configuration: `+avx512vbmi` only; tested across C/C++, 32/64-bit Darwin, and both old/new constant interpreters.
- Important symbols: `_mm512_permutex2var_epi8`, `_mask_`, `_maskz_`, `_mask2_` variants; `_mm512_permutexvar_epi8`; `_mm512_multishift_epi64_epi8` and masked forms. Expected LLVM intrinsics are `@llvm.x86.avx512.vpermi2var.qi.512`, `@llvm.x86.avx512.permvar.qi.512`, and `@llvm.x86.avx512.pmultishift.qb.512`.
- Dependencies: `<immintrin.h>` plus helper macros like `match_v64qu`.
- Integration role: regression coverage for Clang’s lowering of byte-lane permutation/multishift builtins and for constant folding of their byte-selection semantics.
- Risks: no coverage for 128/256-bit VL forms here; only positive cases are checked. `_mask2_` is easy to misread because the merge source differs from `_mask_`, so future edits are error-prone.
- Study notes: the constexpr vectors are intentionally patterned to make source-selection obvious: indices below/above 64 distinguish `A` vs `B`, alternating masks show merge/zero behavior, and multishift tests use repeated shift-control bytes to make extracted nibbles visually predictable.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vbmi2-builtins.c`
- Purpose: broad regression suite for AVX-512 VBMI2 builtins covering compress/expand, masked loads/stores, fixed-immediate double-shift intrinsics, and variable-count double-shift intrinsics.
- Configuration: `+avx512vbmi2`; C/C++, 32/64-bit Darwin, old/new constant interpreters.
- Important symbols: compress/expand intrinsics for `epi16` and `epi8`; `compressstoreu` / `expandloadu`; fixed-count `_shldi_` / `_shrdi_` families lowering to `llvm.fshl` / `llvm.fshr` with splat immediates; variable-count `_shldv_` / `_shrdv_` families lowering to vector `llvm.fshl` / `llvm.fshr`.
- Dependencies: `<immintrin.h>` and `builtin_test_helpers.h`; masks span `__mmask8`, `__mmask16`, `__mmask32`, `__mmask64`.
- Integration role: this is a high-value ABI/codegen test because it checks both x86-specific intrinsics (`llvm.x86.avx512.mask.compress/expand...`) and generic LLVM funnel-shift intrinsics used by header builtins.
- Risks: the file is dense and easy to regress by changing one immediate or expected lane result. Codegen wrappers and constexpr calls often use different immediates, so a reader must not assume the numeric examples correspond to the wrapper’s `CHECK` value.
- Study notes: split the file mentally into four blocks: compress/expand, fixed-immediate shifts, variable shifts, then masked vs maskz semantics. The fixed-immediate tests are especially useful for understanding when Clang lowers to generic IR instead of an x86-named intrinsic.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vbmivl-builtin.c`
- Purpose: AVX-512 VBMI + VL + BW coverage for 128-bit and 256-bit byte permutation and multishift intrinsics.
- Configuration: requires `+avx512vbmi`, `+avx512vl`, and `+avx512bw`; runs in C/C++, 32/64-bit Darwin, with and without the experimental constant interpreter.
- Important symbols: `_mm/_mm256_permutexvar_epi8`, `_permutex2var_epi8`, `_mask2_`, `_mask_`, `_maskz_`, plus `_mm/_mm256_multishift_epi64_epi8`. Expected lowering uses `permvar.qi.128/256`, `vpermi2var.qi.128/256`, and `pmultishift.qb.128/256`.
- Dependencies: `<immintrin.h>` and helper matchers `match_v16qu` / `match_v32qu`.
- Integration role: complements the 512-bit VBMI test by proving the same intrinsics lower correctly in VL mode and that `+avx512bw` is present for byte-lane operations.
- Risks: naming is slightly inconsistent (`builtin` singular in filename), which matters when grepping. Only representative constexpr permutations are checked; there is no full combinatorial mask/index coverage.
- Study notes: the test patterns are scaled-down versions of the 512-bit VBMI cases, useful for comparing how the same semantics map onto 16-byte and 32-byte vectors.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vl-builtins-constrained-cmp.c`
- Purpose: strict-FP CodeGen test for AVX-512VL compare-mask intrinsics over `__m256/__m256d/__m128/__m128d`.
- Configuration: single run with `+avx512f +avx512vl` and `-ffp-exception-behavior=strict`.
- Important symbols: exhaustive wrappers for `_mm{,256}_cmp_ps_mask`, `_mask_cmp_ps_mask`, `_cmp_pd_mask`, `_mask_cmp_pd_mask`, across all `_CMP_*` predicate constants from `0` to `31`. `CHECK` lines verify the immediate predicate passed into `@llvm.x86.avx512.mask.cmp.ps.{128,256}` and `...cmp.pd.{128,256}`.
- Dependencies: only `<immintrin.h>`.
- Integration role: verifies that even in strict floating-point mode, these header intrinsics lower to x86 compare-mask intrinsics with the correct predicate encoding, rather than drifting to different IR forms or mis-encoding the immediate.
- Risks: this is exhaustive in predicate count but shallow in behavior: it checks immediate mapping, not runtime compare semantics. The file is repetitive, so accidental copy/paste mistakes are the main maintenance hazard.
- Study notes: use this as a predicate-to-immediate lookup table. The key distinction is `ps` vs `pd` and 128 vs 256 widths; the mask parameter is simply threaded through to the LLVM intrinsic.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vl-builtins-constrained.c`
- Purpose: tests how AVX-512VL conversion intrinsics interact with strict vs unconstrained FP IR generation.
- Configuration: requires `x86-registered-target`; runs on Linux and MSVC-style targets, with and without `-ffp-exception-behavior=strict`. `FileCheck` prefixes distinguish shared structure (`COMMON`, `COMMONIR`) from `UNCONSTRAINED` vs `CONSTRAINED`.
- Important symbols: `_mm/_mm256_mask{,z}_cvtph_ps` are checked for generic IR sequences ending in either plain `fpext` or `llvm.experimental.constrained.fpext`. `_mm/_mm256_mask{,z}_cvtps_ph` and `_cvt_roundps_ph` forms are checked to call `@llvm.x86.avx512.mask.vcvtps2ph.{128,256}`.
- Dependencies: `<immintrin.h>` only.
- Integration role: this is a bridge test between Clang frontend FP-mode handling and x86 intrinsic lowering. It confirms half-to-float expansion honors strict FP via constrained IR, while float-to-half conversion stays on the target intrinsic path.
- Risks: only conversion lowering is covered; it does not validate runtime exceptions or rounding behavior beyond intrinsic selection. The tests depend on exact IR shape (`bitcast`, `shufflevector`, constrained call), so backend/frontend refactors may require coordinated updates.
- Study notes: the most important distinction is semantic: `cvtph_ps` is decomposed into generic IR plus optional constrained FP, while `cvtps_ph` remains a target intrinsic because of rounding-mode encoding and instruction-specific behavior.
