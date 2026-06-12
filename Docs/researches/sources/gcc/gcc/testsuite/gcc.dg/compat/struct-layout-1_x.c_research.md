# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-layout-1_x.c

## Purpose
This file is a GCC testsuite compatibility and ABI-shape regression case for `struct-layout-1_x.c`. Its primary harness contract is directive-selected compile or runtime coverage under DejaGnu. Inline options further shape the scenario with -w.

## Important APIs/data structures
- The file keeps its API surface intentionally minimal and relies mostly on inline directives and spelling-sensitive source constructs.

## Control flow
Control flow is shallow and the testcase mainly triggers compiler behavior through declarations, expressions, or directives. There is little statement-level flow beyond one-shot setup or direct validation. Compatibility cases generally split responsibilities across paired `x`, `y`, and `main` translation units, so flow here is only one lane of a multi-file ABI check.

## Dependencies
Direct includes: "struct-layout-1_x1.h", "struct-layout-1_test.h", "struct-layout-1_x2.h". This file depends on sibling compat sources to compare layouts, calling convention details, or by-value return behavior across compilation variants.

## Integration points
`dg-options` contributes -w. The path `sources/gcc/gcc/testsuite/gcc.dg/compat/struct-layout-1_x.c` participates in the `gcc.dg/compat` harness style, where multiple translation units are compiled under variant options and then compared for ABI compatibility at link or runtime.

## Risks
Compat tests are especially vulnerable to ABI drift because they validate layout, calling convention, and cross-translation-unit agreement rather than isolated source semantics.

## Test/build signals
Build/test signal summary: 5 source lines, 158 bytes, 1 `dg-options` markers, multi-translation-unit ABI compatibility participation.
