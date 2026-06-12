# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-blendv-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-blendv-1.c` is a GCC AVX512VL target test that constrains code generation, vector lowering, or PR-specific regression behavior for one focused instruction family.

## Important APIs/data structures
Defined entry points are `foo, foo2, foo3, foo4, foo5, foo6`. direct compiler builtins include `__builtin_ia32_blendvps, __builtin_ia32_blendvps256, __builtin_ia32_blendvpd, __builtin_ia32_blendvpd256, __builtin_ia32_pblendvb128, __builtin_ia32_pblendvb256`.

## Control flow
Each top-level function (`foo, foo2, foo3, foo4, foo5, foo6`) is intentionally narrow. It forwards operands into one intrinsic or one included helper pattern so the backend emits a stable instruction sequence for later regex matching.

## Dependencies
The file depends on headers and helper sources `none`, effective-target gates `none`, and compile options `"-O2 -mavx512vl"`. Those constraints make the test meaningful only when GCC is configured to expose AVX512VL plus any companion features such as FMA, BW, DQ, VAES, or vectorizer dumping.

## Integration points
The file integrates with the GCC i386 testsuite through `dg-do`, target options, and `dg-final` post-processing. Assembler scans connect the source to final instruction spelling, masking syntax, memory broadcast notation, and the absence of unwanted fallback instructions. A representative post-build contract is `scan-assembler-times {pblendvb[\t ]*%xmm} 1`.

## Risks
The primary maintenance risk is brittle textual matching: harmless changes in register allocation, mnemonic aliases, or pretty-printing can fail the regex even when semantics are still correct.

## Test/build signals
Build/run mode is `compile` with target gates `none` and options `"-O2 -mavx512vl"`. Observed post-build signals are `scan-assembler=6`, `scan-assembler-times=6`, `scan-assembler-not=0`, `scan-tree-dump=0`, `check-function-bodies=0`, `dg-error=0`, and `dg-warning=0`. Local attributes affecting code shape are `vector_size (16, vector_size (32`.
