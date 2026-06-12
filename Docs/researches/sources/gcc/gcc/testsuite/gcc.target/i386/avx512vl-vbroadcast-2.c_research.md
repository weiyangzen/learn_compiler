# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vbroadcast-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vbroadcast-2.c` is a direct intrinsic smoke test for AVX512VL builtins exposed through `<immintrin.h>`. The file is deliberately small so backend emission can be matched against specific assembly patterns.

## Important APIs/data structures
Defined entry points are `f1, f2, f3, f4`. key intrinsics are `_mm256_broadcastsi128_si256, _mm256_broadcast_ps, _mm256_broadcast_pd`. the main data structures are vector and mask types `__m128i, __m256i, __m128, __m256, __m128d, __m256d`.

## Control flow
Each top-level function (`f1, f2, f3, f4`) is intentionally narrow. It forwards operands into one intrinsic or one included helper pattern so the backend emits a stable instruction sequence for later regex matching.

## Dependencies
The file depends on headers and helper sources `<x86intrin.h>`, effective-target gates `none`, and compile options `"-O2 -mavx512vl -mno-avx512dq"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. Assembler scans connect the source to final instruction spelling, masking syntax, memory broadcast notation, and the absence of unwanted fallback instructions. A representative post-build contract is `scan-assembler "vinserti32x4\[^\n\r]*(xmm16\[^\n\r]*ymm16\[^\n\r]*ymm16|ymm16\[^\n\r]*ymm16\[^\n\r]*xmm16)"`.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct.

## Test/build signals
Build/run mode is `compile { target { ! ia32 } }` with target gates `none` and options `"-O2 -mavx512vl -mno-avx512dq"`. Observed post-build signals are `scan-assembler=3`, `scan-assembler-times=1`, `scan-assembler-not=0`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `none`.
