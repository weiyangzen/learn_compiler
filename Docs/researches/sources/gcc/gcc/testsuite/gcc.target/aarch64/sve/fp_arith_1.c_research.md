# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/fp_arith_1.c

## Purpose
Exercises vectorized floating add/subtract with both register and immediate operands. The loops are chosen to probe which constants map to direct SVE FP immediate encodings and which values must be materialized in vector registers.

## Important APIs/data structures
Key macros include DO_REGREG_OPS, DO_IMMEDIATE_OPS, DO_ARITH_OPS. Important instruction mnemonics referenced by the checks are fadd, fsub.

## Control flow
The file's executable logic is small and test-oriented: 2 `for` loop(s), assembler scan directives that count or forbid key instructions. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives.

## Integration points
The test integrates the loop vectorizer with AArch64-specific instruction selection. A small scalar loop is expected to be recognized as a higher-level vector idiom and then matched onto one of the SVE arithmetic, gather, conversion, or rounding instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width.

## Test/build signals
`dg-do`: assemble { target aarch64_asm_sve_ok }. `dg-options`: "-O3 --save-temps". `dg-final` checks: 30 directive(s), including { dg-final { scan-assembler {\tfadd\tz[0-9]+\.h, p[0-7]/m, z[0-9]+\.h, z[0-9]+\.h\n} } }, { dg-final { scan-assembler-times {\tfadd\tz[0-9]+\.h, p[0-7]/m, z[0-9]+\.h, #1.0\n} 2 } }, { dg-final { scan-assembler-times {\tfadd\tz[0-9]+\.h, p[0-7]/m, z[0-9]+\.h, #0.5\n} 2 } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
