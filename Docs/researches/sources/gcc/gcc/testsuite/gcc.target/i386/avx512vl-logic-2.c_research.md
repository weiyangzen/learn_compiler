# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-logic-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-logic-2.c` is a direct intrinsic smoke test for AVX512VL builtins exposed through `<immintrin.h>`. The file is deliberately small so backend emission can be matched against specific assembly patterns.

## Important APIs/data structures
Defined entry points are `f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, and 6 more`. key intrinsics are `_mm_and_pd, _mm_or_pd, _mm_xor_pd, _mm_andnot_pd, _mm_and_ps, _mm_or_ps, _mm_xor_ps, _mm_andnot_ps, _mm256_and_pd, _mm256_or_pd, and 6 more`. the main data structures are vector and mask types `__m128d, __m128, __m256d, __m256`.

## Control flow
Each top-level function (`f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, and 6 more`) is intentionally narrow. It forwards operands into one intrinsic or one included helper pattern so the backend emits a stable instruction sequence for later regex matching.

## Dependencies
The file depends on headers and helper sources `<x86intrin.h>`, effective-target gates `none`, and compile options `"-O2 -mavx512vl -mno-avx512dq"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. Assembler scans connect the source to final instruction spelling, masking syntax, memory broadcast notation, and the absence of unwanted fallback instructions. A representative post-build contract is `scan-assembler-times "vpandq\[^\n\r\]*xmm\[0-9\]" 1`.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct.

## Test/build signals
Build/run mode is `compile { target { ! ia32 } }` with target gates `none` and options `"-O2 -mavx512vl -mno-avx512dq"`. Observed post-build signals are `scan-assembler=16`, `scan-assembler-times=16`, `scan-assembler-not=0`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `none`.
