# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vfixupimmpd-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vfixupimmpd-1.c` is a direct intrinsic smoke test for AVX512VL builtins exposed through `<immintrin.h>`. The file is deliberately small so backend emission can be matched against specific assembly patterns.

## Important APIs/data structures
Defined entry points are `avx512vl_test`. key intrinsics are `_mm256_fixupimm_pd, _mm256_mask_fixupimm_pd, _mm256_maskz_fixupimm_pd, _mm_fixupimm_pd, _mm_mask_fixupimm_pd, _mm_maskz_fixupimm_pd`. the main data structures are vector and mask types `__m256d, __m256i, __m128d, __m128i, __mmask8`. observable globals include `xx, yy, x2, y2, m`.

## Control flow
Each top-level function (`avx512vl_test`) is intentionally narrow. It forwards operands into one intrinsic or one included helper pattern so the backend emits a stable instruction sequence for later regex matching.

## Dependencies
The file depends on headers and helper sources `<immintrin.h>`, effective-target gates `none`, and compile options `"-O2 -mavx512vl"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. Assembler scans connect the source to final instruction spelling, masking syntax, memory broadcast notation, and the absence of unwanted fallback instructions. A representative post-build contract is `scan-assembler-times "vfixupimmpd\[ \\t\]+\[^\{\n\]*%ymm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#)" 1`.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct.

## Test/build signals
Build/run mode is `compile` with target gates `none` and options `"-O2 -mavx512vl"`. Observed post-build signals are `scan-assembler=4`, `scan-assembler-times=4`, `scan-assembler-not=0`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `none`.
