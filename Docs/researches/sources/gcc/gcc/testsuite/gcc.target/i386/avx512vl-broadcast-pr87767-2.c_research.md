# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-broadcast-pr87767-2.c

## Purpose
PR target/87767. In the GCC i386 testsuite, `sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-broadcast-pr87767-2.c` narrows that intent to AVX512VL code generation or execution behavior.

## Important APIs/data structures
Defined entry points are `test_128`. local macro parameters are `AVX512DQ, AVX512VL, RTEST`. shared helper sources are `avx512f-helper.h, avx512vl-broadcast-pr87767-1.c`.

## Control flow
Runtime control starts in `test_128` and proceeds through explicit initialization, vector operations, and post-check comparisons. Any mismatch falls through to `abort`, so semantic validation is encoded directly in the C control flow.

## Dependencies
The file depends on headers and helper sources `"avx512f-helper.h", "avx512vl-broadcast-pr87767-1.c", avx512f-helper.h, avx512vl-broadcast-pr87767-1.c`, effective-target gates `avx512dq, avx512vl`, and compile options `"-O2 -mavx512f -mavx512dq -mavx512vl"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. By including `avx512f-helper.h, avx512vl-broadcast-pr87767-1.c`, it also participates in the local AVX512 helper network that reuses common test bodies across AVX512F, AVX512DQ, AVX512BW, and AVX512VL variants.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct. Shared helper inclusions concentrate coverage, but a single helper edit can invalidate many concrete AVX512VL wrapper files at once.

## Test/build signals
Build/run mode is `run` with target gates `avx512dq, avx512vl` and options `"-O2 -mavx512f -mavx512dq -mavx512vl"`. Observed post-build signals are `scan-assembler=0`, `scan-assembler-times=0`, `scan-assembler-not=0`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `none`.
