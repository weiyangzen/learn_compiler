# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/union-check.h

## Purpose
This file is a GCC testsuite compatibility and ABI-shape regression case for `union-check.h`. Its primary harness contract is directive-selected compile or runtime coverage under DejaGnu. The visible executable or macro entry surface centers on CHECK_CHAR, TYPE, CHECK_SHORT, CHECK_INT, CHECK_LONG.

## Important APIs/data structures
- Function-like entry points or invoked helpers: CHECK_CHAR, TYPE, CHECK_SHORT, CHECK_INT, CHECK_LONG.
- Preprocessor fixtures: CHECK_CHAR, CHECK_SHORT, CHECK_INT, CHECK_LONG.

## Control flow
Interesting behavior is reached through CHECK_CHAR, TYPE, CHECK_SHORT, CHECK_INT, CHECK_LONG. Visible control constructs include 4 `if`. Compatibility cases generally split responsibilities across paired `x`, `y`, and `main` translation units, so flow here is only one lane of a multi-file ABI check.

## Dependencies
This file depends on sibling compat sources to compare layouts, calling convention details, or by-value return behavior across compilation variants.

## Integration points
The path `sources/gcc/gcc/testsuite/gcc.dg/compat/union-check.h` participates in the `gcc.dg/compat` harness style, where multiple translation units are compiled under variant options and then compared for ABI compatibility at link or runtime.

## Risks
Compat tests are especially vulnerable to ABI drift because they validate layout, calling convention, and cross-translation-unit agreement rather than isolated source semantics.

## Test/build signals
Build/test signal summary: 34 source lines, 649 bytes, multi-translation-unit ABI compatibility participation.
