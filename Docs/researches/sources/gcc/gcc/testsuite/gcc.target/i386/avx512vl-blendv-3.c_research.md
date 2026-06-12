# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-blendv-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-blendv-3.c` is a GCC AVX512VL target test that constrains code generation, vector lowering, or PR-specific regression behavior for one focused instruction family.

## Important APIs/data structures
shared helper sources are `blendv-3.c`.

## Control flow
There is little explicit runtime sequencing in the file. The meaningful flow is the testsuite pipeline: preprocess the source, compile with AVX512VL flags, and then compare assembler or vectorizer output against the embedded directives.

## Dependencies
The file depends on headers and helper sources `"blendv-3.c", blendv-3.c`, effective-target gates `none`, and compile options `"-mavx512vl -mavx512bw -O2"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. Assembler scans connect the source to final instruction spelling, masking syntax, memory broadcast notation, and the absence of unwanted fallback instructions. By including `blendv-3.c`, it also participates in the local AVX512 helper network that reuses common test bodies across AVX512F, AVX512DQ, AVX512BW, and AVX512VL variants. A representative post-build contract is `scan-assembler-times {vp?blendv(?:b|p[sd])[ \t]*} 6`.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct. Shared helper inclusions concentrate coverage, but a single helper edit can invalidate many concrete AVX512VL wrapper files at once. Negative scans are especially fragile because any newly introduced fallback, scheduling artifact, or dead-code residue can trip them.

## Test/build signals
Build/run mode is `compile` with target gates `none` and options `"-mavx512vl -mavx512bw -O2"`. Observed post-build signals are `scan-assembler=2`, `scan-assembler-times=1`, `scan-assembler-not=1`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `none`.
