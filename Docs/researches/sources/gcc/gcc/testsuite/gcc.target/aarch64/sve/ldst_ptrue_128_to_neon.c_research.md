# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/ldst_ptrue_128_to_neon.c

## Purpose
Verifies that fixed 128-bit SVE predicate patterns can collapse to plain Neon `ldr`/`str` operations. The wrappers use `svptrue` or pattern predicates and then perform loads/stores through ACLE so the backend can recognize the fixed-width mapping.

## Important APIs/data structures
Key macros include TEST. Header dependencies visible in the file are <arm_sve.h>. Important instruction mnemonics referenced by the checks are ldr, q0, str.

## Control flow
The file's executable logic is small and test-oriented: assembler scan directives that count or forbid key instructions. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <arm_sve.h>. `arm_sve.h` provides the ACLE SVE types and intrinsics being validated.

## Integration points
The file integrates ACLE or builtin vector operations with the AArch64 SVE backend. It is specifically checking the transition from frontend vector semantics to concrete lane, predicate, gather, or fixed-width load/store instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2 -msve-vector-bits=128". `dg-final` checks: 2 directive(s), including { dg-final { scan-assembler-times {\tldr\tq0, \[x0\]} 24 } }, { dg-final { scan-assembler-times {\tstr\tq0, \[x0\]} 24 } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
