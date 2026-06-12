# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/fminnm_1.c

## Purpose
Checks `fmaxnm`/`fminnm` lowering with immediate operands and fallback materialization. The loops use builtin min/max-number operations with constants so GCC must select the immediate forms when legal and synthesize vector constants when immediate encoding is unavailable.

## Important APIs/data structures
Key macros include FN. Header dependencies visible in the file are "fmaxnm_1.c". Local include integration points are sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/fmaxnm_1.c. Important instruction mnemonics referenced by the checks are fminnm, fmov.

## Control flow
The file's executable logic is small and test-oriented: assembler scan directives that count or forbid key instructions. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes "fmaxnm_1.c". Local source/template coupling is present through sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/fmaxnm_1.c.

## Integration points
The test integrates the loop vectorizer with AArch64-specific instruction selection. A small scalar loop is expected to be recognized as a higher-level vector idiom and then matched onto one of the SVE arithmetic, gather, conversion, or rounding instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2 -ftree-vectorize". `dg-final` checks: 12 directive(s), including { dg-final { scan-assembler-times {\tfminnm\tz[0-9]+\.h, p[0-7]/m, z[0-9]+\.h, #0\.0\n} 1 } }, { dg-final { scan-assembler-times {\tfminnm\tz[0-9]+\.s, p[0-7]/m, z[0-9]+\.s, #0\.0\n} 1 } }, { dg-final { scan-assembler-times {\tfminnm\tz[0-9]+\.d, p[0-7]/m, z[0-9]+\.d, #0\.0\n} 1 } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
