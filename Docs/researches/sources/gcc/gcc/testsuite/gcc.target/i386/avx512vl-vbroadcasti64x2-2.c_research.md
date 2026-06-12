# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vbroadcasti64x2-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vbroadcasti64x2-2.c` is a width-adaptation wrapper around an existing AVX512F, AVX512DQ, or AVX512BW test body. It reuses the shared implementation while retargeting the contract to AVX512VL 128-bit or 256-bit vector lengths.

## Important APIs/data structures
Defined entry points are `test_128`. local macro parameters are `AVX512VL, AVX512F_LEN, AVX512F_LEN_HALF`. shared helper sources are `avx512dq-vbroadcasti64x2-2.c`.

## Control flow
The wrapper itself is shallow: it defines AVX512VL-specific width macros, includes `avx512dq-vbroadcasti64x2-2.c`, and relies on the imported implementation to provide the real test logic for each selected lane width.

## Dependencies
The file depends on headers and helper sources `"avx512dq-vbroadcasti64x2-2.c", avx512dq-vbroadcasti64x2-2.c`, effective-target gates `avx512vl, avx512dq`, and compile options `"-O2 -mavx512dq -mavx512vl"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. By including `avx512dq-vbroadcasti64x2-2.c`, it also participates in the local AVX512 helper network that reuses common test bodies across AVX512F, AVX512DQ, AVX512BW, and AVX512VL variants.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct. Shared helper inclusions concentrate coverage, but a single helper edit can invalidate many concrete AVX512VL wrapper files at once.

## Test/build signals
Build/run mode is `run` with target gates `avx512vl, avx512dq` and options `"-O2 -mavx512dq -mavx512vl"`. Observed post-build signals are `scan-assembler=0`, `scan-assembler-times=0`, `scan-assembler-not=0`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `none`.
