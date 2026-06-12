# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/fnma_match.c

## Purpose
Checks integer multiply-subtract pattern matching across signed/unsigned reinterpretations. The functions are intentionally written as arithmetic identities like `c - a*b` and `c + (-a)*b` so the backend can fold them to `msb`/`mls` without extra negations.

## Important APIs/data structures
Visible helpers or generated entry points include __vector_size__, g, g_, h, h_, x, x_, y, y_, z, z_. Important instruction mnemonics referenced by the checks are msb, mls, neg.

## Control flow
The file's executable logic is small and test-oriented: assembler scan directives that count or forbid key instructions. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives.

## Integration points
Integration is mainly between the C test harness, the vectorizer or ACLE builtin expander, and the AArch64 SVE code generator that the final assembler checks observe.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. Operand order and negation placement are the critical risks because several similar fused instructions exist.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2 -march=armv9-a -msve-vector-bits=256". `dg-final` checks: 3 directive(s), including { dg-final { scan-assembler-times "\\tmsb\\t" 5 } }, { dg-final { scan-assembler-times "\\tmls\\t" 5 } }, { dg-final { scan-assembler-not "\\tneg\\t" } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
