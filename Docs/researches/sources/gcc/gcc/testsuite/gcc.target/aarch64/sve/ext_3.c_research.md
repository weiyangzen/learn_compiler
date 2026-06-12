# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/ext_3.c

## Purpose
Covers extraction/concatenation shuffles that GCC should lower to SVE `ext` instructions. The family spans same-vector and two-vector permutations, different lane widths, and offsets chosen to expose boundary handling for byte-based extraction.

## Important APIs/data structures
Visible helpers or generated entry points include vector_size, foo, volatile. Important instruction mnemonics referenced by the checks are movprfx, z0, ext.

## Control flow
Control flow is intentionally minimal. Macros expand into many small wrappers whose only real operation is a shuffle, extract, or ACLE call, leaving the assembly directives to validate how GCC lowers each case.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives.

## Integration points
The file integrates ACLE or builtin vector operations with the AArch64 SVE backend. It is specifically checking the transition from frontend vector semantics to concrete lane, predicate, gather, or fixed-width load/store instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. These tests focus on byte-offset math; a wrong offset scale or source ordering error will still assemble but will change the visible permutation.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O -msve-vector-bits=1024". `dg-final` checks: 1 directive(s), including { dg-final { scan-assembler {\tmovprfx\tz0, z1\n\text\tz0\.b, z0\.b, z1\.b, #84\n} } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
