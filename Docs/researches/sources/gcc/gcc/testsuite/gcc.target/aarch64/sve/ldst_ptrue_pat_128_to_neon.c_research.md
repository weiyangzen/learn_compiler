# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/ldst_ptrue_pat_128_to_neon.c

## Purpose
Verifies that fixed 128-bit SVE predicate patterns can collapse to plain Neon `ldr`/`str` operations. The wrappers use `svptrue` or pattern predicates and then perform loads/stores through ACLE so the backend can recognize the fixed-width mapping.

## Important APIs/data structures
Visible helpers or generated entry points include _1, _2, foo, svld1_s8, svptrue_b16. Key macros include TEST, TEST64, TEST32, TEST16, TEST8, T. Header dependencies visible in the file are <arm_sve.h>. Important instruction mnemonics referenced by the checks are ldr, q0, d0, s0, h0, b0, str, ptrue, ld1b.

## Control flow
The file's executable logic is small and test-oriented: assembler scan directives that count or forbid key instructions. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <arm_sve.h>. `arm_sve.h` provides the ACLE SVE types and intrinsics being validated.

## Integration points
The file integrates ACLE or builtin vector operations with the AArch64 SVE backend. It is specifically checking the transition from frontend vector semantics to concrete lane, predicate, gather, or fixed-width load/store instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2". `dg-final` checks: 11 directive(s), including { dg-final { scan-assembler-times {\tldr\tq0, \[x0\]} 24 } }, { dg-final { scan-assembler-times {\tldr\td0, \[x0\]} 24 } }, { dg-final { scan-assembler-times {\tldr\ts0, \[x0\]} 18 } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
