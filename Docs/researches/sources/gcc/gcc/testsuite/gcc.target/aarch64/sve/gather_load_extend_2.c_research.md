# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/gather_load_extend_2.c

## Purpose
Covers gather loads that also require sign or zero extension before accumulation. The loops intentionally mix narrow source arrays with wider destinations and several index representations so GCC must combine the addressing mode, extending load, and widening arithmetic correctly.

## Important APIs/data structures
Key macros include TEST_LOOP, TEST_ALL. Header dependencies visible in the file are <stdint.h>. Important instruction mnemonics referenced by the checks are ld1sb, ld1sh, ld1sw, ld1w, sxt.

## Control flow
The file's executable logic is small and test-oriented: 1 `for` loop(s), assembler scan directives that count or forbid key instructions. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <stdint.h>. `stdint.h` supplies fixed-width element types so lane sizes are explicit.

## Integration points
The test integrates the loop vectorizer with AArch64-specific instruction selection. A small scalar loop is expected to be recognized as a higher-level vector idiom and then matched onto one of the SVE arithmetic, gather, conversion, or rounding instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. Sign-vs-zero extension and the point at which the extension occurs are the highest-risk details.

## Test/build signals
`dg-do`: none. `dg-options`: "-O2 -ftree-vectorize". `dg-final` checks: 8 directive(s), including { dg-final { scan-assembler-times {\tld1sb\tz[0-9]+\.s, p[0-7]/z, \[x[0-9]+, z[0-9]+\.s, uxtw\]\n} 2 } }, { dg-final { scan-assembler-times {\tld1sb\tz[0-9]+\.d, p[0-7]/z, \[x[0-9]+, z[0-9]+\.d\]\n} 1 } }, { dg-final { scan-assembler-times {\tld1sh\tz[0-9]+\.s, p[0-7]/z, \[x[0-9]+, z[0-9]+\.s, uxtw 1\]\n} 1 } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
