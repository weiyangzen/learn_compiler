# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-gf2p8affineinvqb-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-gf2p8affineinvqb-2.c` is a GCC AVX512VL target test that constrains code generation, vector lowering, or PR-specific regression behavior for one focused instruction family.

## Important APIs/data structures
local macro parameters are `AVX512VL, AVX512F_LEN, AVX512F_LEN_HALF`. shared helper sources are `avx512f-gf2p8affineinvqb-2.c`.

## Control flow
The wrapper itself is shallow: it defines AVX512VL-specific width macros, includes `avx512f-gf2p8affineinvqb-2.c`, and relies on the imported implementation to provide the real test logic for each selected lane width.

## Dependencies
The file depends on headers and helper sources `"avx512f-gf2p8affineinvqb-2.c", avx512f-gf2p8affineinvqb-2.c`, effective-target gates `avx512vl, avx512bw, gfni`, and compile options `"-O2 -mavx512bw -mavx512vl -mgfni"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. By including `avx512f-gf2p8affineinvqb-2.c`, it also participates in the local AVX512 helper network that reuses common test bodies across AVX512F, AVX512DQ, AVX512BW, and AVX512VL variants.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct. Shared helper inclusions concentrate coverage, but a single helper edit can invalidate many concrete AVX512VL wrapper files at once.

## Test/build signals
Build/run mode is `run` with target gates `avx512vl, avx512bw, gfni` and options `"-O2 -mavx512bw -mavx512vl -mgfni"`. Observed post-build signals are `scan-assembler=0`, `scan-assembler-times=0`, `scan-assembler-not=0`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `none`.
