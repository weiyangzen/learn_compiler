# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-broadcast-pr87767-5.c

## Purpose
PR target/87767. In the GCC i386 testsuite, `sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-broadcast-pr87767-5.c` narrows that intent to AVX512VL code generation or execution behavior.

## Important APIs/data structures
local macro parameters are `CONSTANT, FOO`.

## Control flow
There is little explicit runtime sequencing in the file. The meaningful flow is the testsuite pipeline: preprocess the source, compile with AVX512VL flags, and then compare assembler or vectorizer output against the embedded directives.

## Dependencies
The file depends on headers and helper sources `none`, effective-target gates `none`, and compile options `"-O2 -mavx512f -mavx512vl", "-fno-PIE" { target ia32 }, "-mdynamic-no-pic" { target { *-*-darwin* && ia32 } }`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. Assembler scans connect the source to final instruction spelling, masking syntax, memory broadcast notation, and the absence of unwanted fallback instructions. A representative post-build contract is `scan-assembler-times "vpbroadcastd\[\\t \]+%(?:r|e)\[^\n\]*, %xmm\[0-9\]+" 4`.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct.

## Test/build signals
Build/run mode is `compile` with target gates `none` and options `"-O2 -mavx512f -mavx512vl", "-fno-PIE" { target ia32 }, "-mdynamic-no-pic" { target { *-*-darwin* && ia32 } }`. Observed post-build signals are `scan-assembler=4`, `scan-assembler-times=4`, `scan-assembler-not=0`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `vector_size (16, vector_size (32, noipa`.
