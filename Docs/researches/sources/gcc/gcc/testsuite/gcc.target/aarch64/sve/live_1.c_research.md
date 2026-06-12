# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/live_1.c

## Purpose
Exercises extraction of the last live element from a vectorized loop. The test uses a scalar return value derived from the loop-carried last element and checks whether GCC preserves the live value with `lastb` while still vectorizing the update loop.

## Important APIs/data structures
Key macros include EXTRACT_LAST, TEST_ALL. Header dependencies visible in the file are <stdint.h>. Important instruction mnemonics referenced by the checks are whilelo, lastb.

## Control flow
The file's executable logic is small and test-oriented: 1 `for` loop(s), assembler scan directives that count or forbid key instructions. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <stdint.h>. `stdint.h` supplies fixed-width element types so lane sizes are explicit.

## Integration points
The test integrates the loop vectorizer with AArch64-specific instruction selection. A small scalar loop is expected to be recognized as a higher-level vector idiom and then matched onto one of the SVE arithmetic, gather, conversion, or rounding instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width.

## Test/build signals
`dg-do`: assemble { target aarch64_asm_sve_ok }. `dg-options`: "-O2 -ftree-vectorize --save-temps". `dg-final` checks: 10 directive(s), including { dg-final { scan-assembler-times {\twhilelo\tp[0-7].b, } 2 } }, { dg-final { scan-assembler-times {\twhilelo\tp[0-7].h, } 4 } }, { dg-final { scan-assembler-times {\twhilelo\tp[0-7].s, } 4 } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
