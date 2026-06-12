# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/faminmax_2.c

## Purpose
Covers the SVE2 `faminmax` extension and nearby fallbacks. The family tests successful pattern recognition of absolute-min/absolute-max idioms, verifies cases that must stay as ordinary `fabs` plus `fmax`/`fmin`, and includes a negative ACLE diagnostic when `faminmax` is not enabled.

## Important APIs/data structures
Visible helpers or generated entry points include svptrue_b8, svmax_x, svabs_x, svmaxnm_x, svmin_x, svminnm_x. Key macros include TEST_WITH_SVMAX, TEST_WITH_SVMAXNM, TEST_WITH_SVMIN, TEST_WITH_SVMINNM. Header dependencies visible in the file are "arm_sve.h". Local include integration points are sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/arm_sve.h. Important instruction mnemonics referenced by the checks are famax, famin, fabs, fmax, fmin.

## Control flow
The file's executable logic is small and test-oriented: assembler scan directives that count or forbid key instructions. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes "arm_sve.h". Local source/template coupling is present through sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/arm_sve.h. `arm_sve.h` provides the ACLE SVE types and intrinsics being validated.

## Integration points
The test integrates the loop vectorizer with AArch64-specific instruction selection. A small scalar loop is expected to be recognized as a higher-level vector idiom and then matched onto one of the SVE arithmetic, gather, conversion, or rounding instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. This family also guards feature gating: GCC must not accept `faminmax` ACLE entry points when the extension is unavailable.

## Test/build signals
`dg-do`: compile. `dg-options`: none. `dg-final` checks: 11 directive(s), including { dg-final { scan-assembler-not {\tfamax\t} } }, { dg-final { scan-assembler-not {\tfamin\t} } }, { dg-final { scan-assembler-times {\tfabs\tz[0-9]+\.h, p[0-7]/m, z[0-9]+\.h\n} 8 } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
