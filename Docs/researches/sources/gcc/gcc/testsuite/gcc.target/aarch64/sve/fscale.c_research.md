# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/fscale.c

## Purpose
Verifies that scalar `ldexp` builtins can be lowered through SVE `fscale` when the target supports the instruction. The wrappers are tiny on purpose so the function-body matcher can focus on the predicate setup and the final scale instruction.

## Important APIs/data structures
Visible helpers or generated entry points include test_ldexpf16, test_ldexpf, test_ldexp. Important instruction mnemonics referenced by the checks are fscale.

## Control flow
The file's executable logic is small and test-oriented: function-body regex comments that describe the expected lowering. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives.

## Integration points
The test integrates the loop vectorizer with AArch64-specific instruction selection. A small scalar loop is expected to be recognized as a higher-level vector idiom and then matched onto one of the SVE arithmetic, gather, conversion, or rounding instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width.

## Test/build signals
`dg-do`: compile. `dg-options`: none. `dg-final` checks: 1 directive(s), including { dg-final { check-function-bodies "**" "" } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
