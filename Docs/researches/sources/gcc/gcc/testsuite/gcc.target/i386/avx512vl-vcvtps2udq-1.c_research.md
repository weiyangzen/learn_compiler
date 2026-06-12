# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vcvtps2udq-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vcvtps2udq-1.c` is a direct intrinsic smoke test for AVX512VL builtins exposed through `<immintrin.h>`. The file is deliberately small so backend emission can be matched against specific assembly patterns.

## Important APIs/data structures
Defined entry points are `avx512vl_test`. key intrinsics are `_mm256_cvtps_epu32, _mm256_mask_cvtps_epu32, _mm256_maskz_cvtps_epu32, _mm_cvtps_epu32, _mm_mask_cvtps_epu32, _mm_maskz_cvtps_epu32`. the main data structures are vector and mask types `__m256, __m128, __m256i, __m128i, __mmask8`. observable globals include `x1, x2, z1, z2, m`.

## Control flow
Each top-level function (`avx512vl_test`) is intentionally narrow. It forwards operands into one intrinsic or one included helper pattern so the backend emits a stable instruction sequence for later regex matching.

## Dependencies
The file depends on headers and helper sources `<immintrin.h>`, effective-target gates `none`, and compile options `"-mavx512vl -O2"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. Assembler scans connect the source to final instruction spelling, masking syntax, memory broadcast notation, and the absence of unwanted fallback instructions. A representative post-build contract is `scan-assembler-times "vcvtps2udq\[ \\t\]+\[^\{\n\]*%ymm\[0-9\]+(?:\n|\[ \\t\]+#)" 1`.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct.

## Test/build signals
Build/run mode is `compile` with target gates `none` and options `"-mavx512vl -O2"`. Observed post-build signals are `scan-assembler=6`, `scan-assembler-times=6`, `scan-assembler-not=0`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `none`.
