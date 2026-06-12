# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/ext_1.c

## Purpose
Covers extraction/concatenation shuffles that GCC should lower to SVE `ext` instructions. The family spans same-vector and two-vector permutations, different lane widths, and offsets chosen to expose boundary handling for byte-based extraction.

## Important APIs/data structures
Visible helpers or generated entry points include vector_size. Key macros include MASK_2, MASK_4, MASK_8, MASK_16, MASK_32, INDEX_4, INDEX_8, INDEX_16, INDEX_32, DUP_LANE, TEST_ALL. Header dependencies visible in the file are <stdint.h>. Important instruction mnemonics referenced by the checks are tbl, ext.

## Control flow
Control flow is intentionally minimal. Macros expand into many small wrappers whose only real operation is a shuffle, extract, or ACLE call, leaving the assembly directives to validate how GCC lowers each case.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <stdint.h>. `stdint.h` supplies fixed-width element types so lane sizes are explicit.

## Integration points
The file integrates ACLE or builtin vector operations with the AArch64 SVE backend. It is specifically checking the transition from frontend vector semantics to concrete lane, predicate, gather, or fixed-width load/store instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. These tests focus on byte-offset math; a wrong offset scale or source ordering error will still assemble but will change the visible permutation.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O -msve-vector-bits=256". `dg-final` checks: 13 directive(s), including { dg-final { scan-assembler-not {\ttbl\t} } }, { dg-final { scan-assembler-times {\text\tz[0-9]+\.b, z[0-9]+\.b, z[0-9]+\.b, #1\n} 1 } }, { dg-final { scan-assembler-times {\text\tz[0-9]+\.b, z[0-9]+\.b, z[0-9]+\.b, #2\n} 2 } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
