# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-blendv-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-blendv-2.c` is a direct intrinsic smoke test for AVX512VL builtins exposed through `<immintrin.h>`. The file is deliberately small so backend emission can be matched against specific assembly patterns.

## Important APIs/data structures
Defined entry points are `foo, foo2, foo3, foo4, foo5, foo6`. key intrinsics are `_mm_blendv_ps, _mm_setzero_ps, _mm256_blendv_ps, _mm256_set1_ps, _mm_blendv_pd, _mm_set1_pd, _mm256_blendv_pd, _mm256_set1_pd, _mm_blendv_epi8, _mm_set1_epi8, and 2 more`. the main data structures are vector and mask types `__m128, __m256, __m128d, __m256d, __m128i, __m256i`.

## Control flow
Each top-level function (`foo, foo2, foo3, foo4, foo5, foo6`) is intentionally narrow. It forwards operands into one intrinsic or one included helper pattern so the backend emits a stable instruction sequence for later regex matching.

## Dependencies
The file depends on headers and helper sources `<x86intrin.h>`, effective-target gates `none`, and compile options `"-O2 -mavx512vl"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. Assembler scans connect the source to final instruction spelling, masking syntax, memory broadcast notation, and the absence of unwanted fallback instructions. A representative post-build contract is `scan-assembler-not {pblendv}`.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct. Negative scans are especially fragile because any newly introduced fallback, scheduling artifact, or dead-code residue can trip them.

## Test/build signals
Build/run mode is `compile` with target gates `none` and options `"-O2 -mavx512vl"`. Observed post-build signals are `scan-assembler=2`, `scan-assembler-times=0`, `scan-assembler-not=2`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `none`.
