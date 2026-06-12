# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/union-m128-1_y.c

## Purpose
This file is a GCC testsuite compatibility and ABI-shape regression case for `union-m128-1_y.c`. Its primary harness contract is directive-selected compile or runtime coverage under DejaGnu. The visible executable or macro entry surface centers on bar, abort, foo. Inline options further shape the scenario with -O -msse2.

## Important APIs/data structures
- Function-like entry points or invoked helpers: bar, abort, foo.
- File-scope objects or declarative anchors: x.

## Control flow
Interesting behavior is reached through bar, abort, foo. Visible control constructs include 2 `if`. Compatibility cases generally split responsibilities across paired `x`, `y`, and `main` translation units, so flow here is only one lane of a multi-file ABI check.

## Dependencies
Direct includes: <stdlib.h>, "union-m128-1.h". This file depends on sibling compat sources to compare layouts, calling convention details, or by-value return behavior across compilation variants.

## Integration points
`dg-options` contributes -O -msse2. The path `sources/gcc/gcc/testsuite/gcc.dg/compat/union-m128-1_y.c` participates in the `gcc.dg/compat` harness style, where multiple translation units are compiled under variant options and then compared for ABI compatibility at link or runtime.

## Risks
Compat tests are especially vulnerable to ABI drift because they validate layout, calling convention, and cross-translation-unit agreement rather than isolated source semantics.

## Test/build signals
Build/test signal summary: 27 source lines, 406 bytes, 1 `dg-options` markers, multi-translation-unit ABI compatibility participation.
