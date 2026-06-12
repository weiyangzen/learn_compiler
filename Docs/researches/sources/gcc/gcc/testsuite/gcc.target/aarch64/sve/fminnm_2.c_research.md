# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/fminnm_2.c

## Purpose
Checks `fmaxnm`/`fminnm` lowering with immediate operands and fallback materialization. The loops use builtin min/max-number operations with constants so GCC must select the immediate forms when legal and synthesize vector constants when immediate encoding is unavailable.

## Important APIs/data structures
Visible helpers or generated entry points include f1, __builtin_fminf, f2. Important instruction mnemonics referenced by the checks are whilelo, fminnm, fminnmv.

## Control flow
The file's executable logic is small and test-oriented: 2 `for` loop(s), assembler scan directives that count or forbid key instructions. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives.

## Integration points
The test integrates the loop vectorizer with AArch64-specific instruction selection. A small scalar loop is expected to be recognized as a higher-level vector idiom and then matched onto one of the SVE arithmetic, gather, conversion, or rounding instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width.

## Test/build signals
`dg-do`: none. `dg-options`: "-O2 -ftree-vectorize -fno-vect-cost-model". `dg-final` checks: 4 directive(s), including { dg-final { scan-assembler {\twhilelo\t(p[0-7])\.s,.*\tfminnm\tz[0-9]+\.s, \1/m, z[0-9]+\.s, z[0-9]+\.s\n} } }, { dg-final { scan-assembler-times {\tfminnmv\ts[0-9]+, p[0-7], z[0-9]+\.s\n} 1 } }, { dg-final { scan-assembler {\twhilelo\t(p[0-7])\.d,.*\tfminnm\tz[0-9]+\.d, \1/m, z[0-9]+\.d, z[0-9]+\.d\n} } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
