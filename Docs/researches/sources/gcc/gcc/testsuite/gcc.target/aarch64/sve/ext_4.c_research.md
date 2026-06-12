# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/ext_4.c

## Purpose
Covers extraction/concatenation shuffles that GCC should lower to SVE `ext` instructions. The family spans same-vector and two-vector permutations, different lane widths, and offsets chosen to expose boundary handling for byte-based extraction.

## Important APIs/data structures
Visible helpers or generated entry points include vector_size, qi_ext_h_1, qi_ext_h_1_two_op, qi_ext_h_127, qi_ext_s_1, qi_ext_s_63, qi_ext_d_1, qi_ext_d_31, hi_ext_s_1, hi_ext_s_63, hf_ext_s_1, hf_ext_s_60, bf_ext_s_1, bf_ext_s_40, and 10 more. Key macros include PERM0, PERM1, PERM2, PERM3, PERM4, PERM5, PERM6.

## Control flow
Control flow is intentionally minimal. Macros expand into many small wrappers whose only real operation is a shuffle, extract, or ACLE call, leaving the assembly directives to validate how GCC lowers each case.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives.

## Integration points
The file integrates ACLE or builtin vector operations with the AArch64 SVE backend. It is specifically checking the transition from frontend vector semantics to concrete lane, predicate, gather, or fixed-width load/store instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. These tests focus on byte-offset math; a wrong offset scale or source ordering error will still assemble but will change the visible permutation.

## Test/build signals
`dg-do`: assemble { target aarch64_asm_sve_ok }. `dg-options`: "-O -msve-vector-bits=2048 -mlittle-endian --save-temps". `dg-final` checks: 1 directive(s), including { dg-final { check-function-bodies "**" "" } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
