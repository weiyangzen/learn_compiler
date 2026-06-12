# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/fsubr_1.c

## Purpose
Provides a focused GCC AArch64 SVE regression test. Top file comments: none.

## Important APIs/data structures
Key macros include DO_IMMEDIATE_OPS, DO_ARITH_OPS. Important instruction mnemonics referenced by the checks are fsub, fsubr.

## Control flow
The file's executable logic is small and test-oriented: 1 `for` loop(s), assembler scan directives that count or forbid key instructions. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives.

## Integration points
Integration is mainly between the C test harness, the vectorizer or ACLE builtin expander, and the AArch64 SVE code generator that the final assembler checks observe.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width.

## Test/build signals
`dg-do`: assemble { target aarch64_asm_sve_ok }. `dg-options`: "-O3 --save-temps -fno-trapping-math". `dg-final` checks: 15 directive(s), including { dg-final { scan-assembler-times {\tfsub\tz[0-9]+\.h, z[0-9]+\.h, z[0-9]+\.h\n} 3 } }, { dg-final { scan-assembler-times {\tfsubr\tz[0-9]+\.h, p[0-7]/m, z[0-9]+\.h, #1.0\n} 1 } }, { dg-final { scan-assembler-times {\tfsubr\tz[0-9]+\.h, p[0-7]/m, z[0-9]+\.h, #0.5\n} 1 } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
