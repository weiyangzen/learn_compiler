# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vcvtps2ph-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vcvtps2ph-3.c` is a direct intrinsic smoke test for AVX512VL builtins exposed through `<immintrin.h>`. The file is deliberately small so backend emission can be matched against specific assembly patterns.

## Important APIs/data structures
Defined entry points are `f1, f2, f3`. key intrinsics are `_mm_cvtps_ph, _mm256_cvtps_ph`. the main data structures are vector and mask types `__m128, __m128i, __m256`.

## Control flow
Each top-level function (`f1, f2, f3`) is intentionally narrow. It forwards operands into one intrinsic or one included helper pattern so the backend emits a stable instruction sequence for later regex matching.

## Dependencies
The file depends on headers and helper sources `<x86intrin.h>`, effective-target gates `none`, and compile options `"-O2 -mf16c -mavx512vl -masm=att"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. Assembler scans connect the source to final instruction spelling, masking syntax, memory broadcast notation, and the absence of unwanted fallback instructions. A representative post-build contract is `scan-assembler "vcvtps2ph\[^\n\r]*\\\$1\[^\n\r]*%xmm16\[^\n\r]*%xmm17"`.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct.

## Test/build signals
Build/run mode is `compile { target { ! ia32 } }` with target gates `none` and options `"-O2 -mf16c -mavx512vl -masm=att"`. Observed post-build signals are `scan-assembler=3`, `scan-assembler-times=0`, `scan-assembler-not=0`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `none`.
