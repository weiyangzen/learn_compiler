# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/fmla_2.c

## Purpose
Covers fused multiply-add and fused multiply-subtract pattern recognition in vectorized code. The tests are written to separate operand order, negation, and conditional selection so GCC has to choose the right `fmla`, `fmls`, `fmad`, `fmsb`, `fnmad`, `fnmla`, `fnmls`, or `fnmsb` form.

## Important APIs/data structures
Visible helpers or generated entry points include f. Key macros include N. Header dependencies visible in the file are <stdint.h>. Important instruction mnemonics referenced by the checks are fmla, fmad, st1d.

## Control flow
The file's executable logic is small and test-oriented: 1 `for` loop(s), assembler scan directives that count or forbid key instructions. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <stdint.h>. `stdint.h` supplies fixed-width element types so lane sizes are explicit.

## Integration points
The test integrates the loop vectorizer with AArch64-specific instruction selection. A small scalar loop is expected to be recognized as a higher-level vector idiom and then matched onto one of the SVE arithmetic, gather, conversion, or rounding instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. Operand order and negation placement are the critical risks because several similar fused instructions exist.

## Test/build signals
`dg-do`: none. `dg-options`: "-O3". `dg-final` checks: 3 directive(s), including { dg-final { scan-assembler-times {\tfmla\tz[0-9]+\.d, p[0-7]/m, z[0-9]+\.d, z[0-9]+\.d\n} 2 } }, { dg-final { scan-assembler-not {\tfmad\t} } }, { dg-final { scan-assembler-times {\tst1d} 2 } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
