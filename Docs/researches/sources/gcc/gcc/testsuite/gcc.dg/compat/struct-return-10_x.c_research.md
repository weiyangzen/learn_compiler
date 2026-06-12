# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-return-10_x.c

## Purpose
This file is a GCC testsuite compatibility and ABI-shape regression case for `struct-return-10_x.c`. Its primary harness contract is directive-selected compile or runtime coverage under DejaGnu. The visible executable or macro entry surface centers on T, TYPE, DEBUG_FPUTS, struct_return_10_x.

## Important APIs/data structures
- Function-like entry points or invoked helpers: T, TYPE, DEBUG_FPUTS, struct_return_10_x.
- Preprocessor fixtures: T.
- File-scope objects or declarative anchors: return.

## Control flow
Interesting behavior is reached through T, TYPE, DEBUG_FPUTS, struct_return_10_x. Visible control constructs include 1 `if`, 1 `return`. Compatibility cases generally split responsibilities across paired `x`, `y`, and `main` translation units, so flow here is only one lane of a multi-file ABI check.

## Dependencies
Direct includes: "compat-common.h", "fp2-struct-defs.h", "fp2-struct-check.h". This file depends on sibling compat sources to compare layouts, calling convention details, or by-value return behavior across compilation variants.

## Integration points
The path `sources/gcc/gcc/testsuite/gcc.dg/compat/struct-return-10_x.c` participates in the `gcc.dg/compat` harness style, where multiple translation units are compiled under variant options and then compared for ABI compatibility at link or runtime.

## Risks
Compat tests are especially vulnerable to ABI drift because they validate layout, calling convention, and cross-translation-unit agreement rather than isolated source semantics.

## Test/build signals
Build/test signal summary: 119 source lines, 2789 bytes, multi-translation-unit ABI compatibility participation.
