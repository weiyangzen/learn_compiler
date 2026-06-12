# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-fnmadd-sf-xmm-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-fnmadd-sf-xmm-1.c` is a compile-only AVX512VL pattern test that specializes a small macro template into one concrete arithmetic or logical case. Its purpose is to prove that scalar-memory broadcasts and lane width selection lower to the intended instruction form.

## Important APIs/data structures
the main data structures are vector and mask types `__m128`. local macro parameters are `type, vec, op, suffix, SCALAR`. shared helper sources are `avx512-fma-1.h`.

## Control flow
Control flow is mostly synthesized. This file binds macros such as `type, vec, op, suffix, SCALAR` and then includes `avx512-fma-1.h`, which expands into the concrete helper function body and leaves the surrounding `dg-final` rules to validate the emitted instruction.

## Dependencies
The file depends on headers and helper sources `"avx512-fma-1.h", avx512-fma-1.h`, effective-target gates `none`, and compile options `"-mfma -mavx512vl -O2"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. Assembler scans connect the source to final instruction spelling, masking syntax, memory broadcast notation, and the absence of unwanted fallback instructions. By including `avx512-fma-1.h`, it also participates in the local AVX512 helper network that reuses common test bodies across AVX512F, AVX512DQ, AVX512BW, and AVX512VL variants. A representative post-build contract is `scan-assembler-times "vfnmadd...ps\[ \\t\]+\\(%(?:eax|rdi|edi)\\)\\\{1to\[1-8\]+\\\}, %xmm\[0-9\]+, %xmm0" 1`.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct. Shared helper inclusions concentrate coverage, but a single helper edit can invalidate many concrete AVX512VL wrapper files at once. Negative scans are especially fragile because any newly introduced fallback, scheduling artifact, or dead-code residue can trip them.

## Test/build signals
Build/run mode is `compile` with target gates `none` and options `"-mfma -mavx512vl -O2"`. Observed post-build signals are `scan-assembler=2`, `scan-assembler-times=1`, `scan-assembler-not=1`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `none`.
