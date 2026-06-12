# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/fmla_1.c

## Purpose
Covers fused multiply-add and fused multiply-subtract pattern recognition in vectorized code. The tests are written to separate operand order, negation, and conditional selection so GCC has to choose the right `fmla`, `fmls`, `fmad`, `fmsb`, `fnmad`, `fnmla`, `fnmls`, or `fnmsb` form.

## Important APIs/data structures
Visible helpers or generated entry points include vector_size, volatile. Key macros include DO_OP. Important instruction mnemonics referenced by the checks are bfmla, z0, fmla.

## Control flow
The file's executable logic is small and test-oriented: assembler scan directives that count or forbid key instructions. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives.

## Integration points
The test integrates the loop vectorizer with AArch64-specific instruction selection. A small scalar loop is expected to be recognized as a higher-level vector idiom and then matched onto one of the SVE arithmetic, gather, conversion, or rounding instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. Operand order and negation placement are the critical risks because several similar fused instructions exist.

## Test/build signals
`dg-do`: assemble { target aarch64_asm_sve-b16b16_ok }, compile { target { ! aarch64_asm_sve-b16b16_ok } }. `dg-options`: "-O3 -msve-vector-bits=256 --save-temps". `dg-final` checks: 4 directive(s), including { dg-final { scan-assembler-times {\tbfmla\tz0\.h, p[0-7]/m, z2\.h, z4\.h\n} 1 } }, { dg-final { scan-assembler-times {\tfmla\tz0\.h, p[0-7]/m, z2\.h, z4\.h\n} 1 } }, { dg-final { scan-assembler-times {\tfmla\tz0\.s, p[0-7]/m, z2\.s, z4\.s\n} 1 } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
