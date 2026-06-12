# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vcvtps2ph-pr95254.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vcvtps2ph-pr95254.c` is a direct intrinsic smoke test for AVX512VL builtins exposed through `<immintrin.h>`. The file is deliberately small so backend emission can be matched against specific assembly patterns.

## Important APIs/data structures
Defined entry points are `foo, foo1`. key intrinsics are `_mm256_maskz_cvtps_ph, _mm_maskz_cvtps_ph`. the main data structures are vector and mask types `__m128i, __m256, __m128, __mmask8`. observable globals include `res`.

## Control flow
Each top-level function (`foo, foo1`) is intentionally narrow. It forwards operands into one intrinsic or one included helper pattern so the backend emits a stable instruction sequence for later regex matching.

## Dependencies
The file depends on headers and helper sources `none`, effective-target gates `none`, and compile options `"-O2 -mavx512vl -mavx512f"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. Assembler scans connect the source to final instruction spelling, masking syntax, memory broadcast notation, and the absence of unwanted fallback instructions. A representative post-build contract is `scan-assembler-not "vcvtps2ph\[ \\t\]+\[^\{\n\]*%\[xy\]mm\[0-9\]\[^\n\]*res\[^\n\]*\{%k\[1-7\]\}\{z\}(?:\n|\[ \\t\]+#)"`.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct. Negative scans are especially fragile because any newly introduced fallback, scheduling artifact, or dead-code residue can trip them.

## Test/build signals
Build/run mode is `compile` with target gates `none` and options `"-O2 -mavx512vl -mavx512f"`. Observed post-build signals are `scan-assembler=1`, `scan-assembler-times=0`, `scan-assembler-not=1`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `none`.
