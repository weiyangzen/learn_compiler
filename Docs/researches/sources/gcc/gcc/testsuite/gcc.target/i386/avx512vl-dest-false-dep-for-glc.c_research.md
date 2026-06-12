# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-dest-false-dep-for-glc.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-dest-false-dep-for-glc.c` is a direct intrinsic smoke test for AVX512VL builtins exposed through `<immintrin.h>`. The file is deliberately small so backend emission can be matched against specific assembly patterns.

## Important APIs/data structures
Defined entry points are `foo1, foo2, foo3, foo4, foo5, foo6, ioo1, ioo2, ioo3, ioo4, and 20 more`. key intrinsics are `_mm256_permutex_pd, _mm256_mask_permutex_pd, _mm256_maskz_permutex_pd, _mm256_permutexvar_pd, _mm256_mask_permutexvar_pd, _mm256_maskz_permutexvar_pd, _mm256_permutex_epi64, _mm256_mask_permutex_epi64, _mm256_maskz_permutex_epi64, _mm256_permutexvar_epi64, and 20 more`. the main data structures are vector and mask types `__m256i, __m256d, __m128d, __m256, __m128, __mmask16, __mmask8`. observable globals include `m16, m8`.

## Control flow
Each top-level function (`foo1, foo2, foo3, foo4, foo5, foo6, ioo1, ioo2, ioo3, ioo4, and 20 more`) is intentionally narrow. It forwards operands into one intrinsic or one included helper pattern so the backend emits a stable instruction sequence for later regex matching.

## Dependencies
The file depends on headers and helper sources `<immintrin.h>`, effective-target gates `none`, and compile options `"-mavx512f -mtune=generic -mavx512vl -mtune-ctrl=dest_false_dep_for_glc -O2"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. Assembler scans connect the source to final instruction spelling, masking syntax, memory broadcast notation, and the absence of unwanted fallback instructions. A representative post-build contract is `scan-assembler-times "vxorps" 20`.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct.

## Test/build signals
Build/run mode is `compile` with target gates `none` and options `"-mavx512f -mtune=generic -mavx512vl -mtune-ctrl=dest_false_dep_for_glc -O2"`. Observed post-build signals are `scan-assembler=7`, `scan-assembler-times=7`, `scan-assembler-not=0`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `none`.
