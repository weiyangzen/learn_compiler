# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/union-m128-1.h

## Purpose
This file is a GCC testsuite compatibility and ABI-shape regression case for `union-m128-1.h`. Its primary harness contract is directive-selected compile or runtime coverage under DejaGnu.

## Important APIs/data structures
- File-scope objects or declarative anchors: x, u.

## Control flow
Control flow is shallow and the testcase mainly triggers compiler behavior through declarations, expressions, or directives. There is little statement-level flow beyond one-shot setup or direct validation. Compatibility cases generally split responsibilities across paired `x`, `y`, and `main` translation units, so flow here is only one lane of a multi-file ABI check.

## Dependencies
Direct includes: <xmmintrin.h>. This file depends on sibling compat sources to compare layouts, calling convention details, or by-value return behavior across compilation variants.

## Integration points
The path `sources/gcc/gcc/testsuite/gcc.dg/compat/union-m128-1.h` participates in the `gcc.dg/compat` harness style, where multiple translation units are compiled under variant options and then compared for ABI compatibility at link or runtime.

## Risks
Compat tests are especially vulnerable to ABI drift because they validate layout, calling convention, and cross-translation-unit agreement rather than isolated source semantics.

## Test/build signals
Build/test signal summary: 17 source lines, 190 bytes, multi-translation-unit ABI compatibility participation.
