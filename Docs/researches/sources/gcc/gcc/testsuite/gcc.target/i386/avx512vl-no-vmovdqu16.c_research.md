# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-no-vmovdqu16.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-no-vmovdqu16.c` is a GCC AVX512VL target test that constrains code generation, vector lowering, or PR-specific regression behavior for one focused instruction family.

## Important APIs/data structures
Defined entry points are `f8hi, f16hi`.

## Control flow
Each top-level function (`f8hi, f16hi`) is intentionally narrow. It forwards operands into one intrinsic or one included helper pattern so the backend emits a stable instruction sequence for later regex matching.

## Dependencies
The file depends on headers and helper sources `none`, effective-target gates `none`, and compile options `"-O2 -mavx512vl -mno-avx512bw"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. Assembler scans connect the source to final instruction spelling, masking syntax, memory broadcast notation, and the absence of unwanted fallback instructions. A representative post-build contract is `scan-assembler-not "^\[ \t\]*vmovdq\[au\](8|16)"`.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct. Negative scans are especially fragile because any newly introduced fallback, scheduling artifact, or dead-code residue can trip them.

## Test/build signals
Build/run mode is `compile` with target gates `none` and options `"-O2 -mavx512vl -mno-avx512bw"`. Observed post-build signals are `scan-assembler=1`, `scan-assembler-times=0`, `scan-assembler-not=1`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `packed`.
