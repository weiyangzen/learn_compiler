# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-pack-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-pack-2.c` is a direct intrinsic smoke test for AVX512VL builtins exposed through `<immintrin.h>`. The file is deliberately small so backend emission can be matched against specific assembly patterns.

## Important APIs/data structures
Defined entry points are `f1, f2, f3, f4, f5, f6, f7, f8`. key intrinsics are `_mm_packs_epi16, _mm_packs_epi32, _mm_packus_epi16, _mm_packus_epi32, _mm256_packs_epi16, _mm256_packs_epi32, _mm256_packus_epi16, _mm256_packus_epi32`. the main data structures are vector and mask types `__m128i, __m256i`.

## Control flow
Each top-level function (`f1, f2, f3, f4, f5, f6, f7, f8`) is intentionally narrow. It forwards operands into one intrinsic or one included helper pattern so the backend emits a stable instruction sequence for later regex matching.

## Dependencies
The file depends on headers and helper sources `<x86intrin.h>`, effective-target gates `none`, and compile options `"-O2 -mavx512vl -mno-avx512bw"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. Assembler scans connect the source to final instruction spelling, masking syntax, memory broadcast notation, and the absence of unwanted fallback instructions. A representative post-build contract is `scan-assembler-times "vpacksswb\[^\n\r\]*xmm\[0-9\]" 1`.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct. Negative scans are especially fragile because any newly introduced fallback, scheduling artifact, or dead-code residue can trip them.

## Test/build signals
Build/run mode is `compile { target { ! ia32 } }` with target gates `none` and options `"-O2 -mavx512vl -mno-avx512bw"`. Observed post-build signals are `scan-assembler=16`, `scan-assembler-times=8`, `scan-assembler-not=8`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `none`.
