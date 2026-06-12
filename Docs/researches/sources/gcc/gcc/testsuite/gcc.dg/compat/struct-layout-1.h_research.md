# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-layout-1.h

## Purpose
This file is a GCC testsuite compatibility and ABI-shape regression case for `struct-layout-1.h`. Its primary harness contract is directive-selected compile or runtime coverage under DejaGnu. The visible executable or macro entry surface centers on __vector_size__, fn0, fn1, fn2, fn3, fn4, and 26 more.

## Important APIs/data structures
- Function-like entry points or invoked helpers: __vector_size__, fn0, fn1, fn2, fn3, fn4, and 26 more.
- Preprocessor fixtures: v16sf, u16sf, FLDS_MAX, FAIL, __attribute__, atal, and 58 more.
- Typedef surface: qi, hi, si, di, sf, df, and 86 more.
- Struct types: Info.
- Enum types: E0, E1, E2, E3, E4, E5, and 4 more.
- File-scope objects or declarative anchors: qi, hi, si, di, sf, df, and 90 more.
- Attributes exercised directly: __vector_size__ (8, __vector_size__ (16, aligned, packed, aligned, packed, packed, aligned, and 19 more.

## Control flow
Interesting behavior is reached through __vector_size__, fn0, fn1, fn2, fn3, fn4, and 26 more. Visible control constructs include 10 `if`. Compatibility cases generally split responsibilities across paired `x`, `y`, and `main` translation units, so flow here is only one lane of a multi-file ABI check.

## Dependencies
Direct includes: <limits.h>, <stdarg.h>, <stdbool.h>, <stdlib.h>, <stdio.h>, <string.h>, and 2 more. Attribute syntax participates via __vector_size__ (8, __vector_size__ (16, aligned, packed, aligned, packed, packed, aligned, and 19 more. This file depends on sibling compat sources to compare layouts, calling convention details, or by-value return behavior across compilation variants.

## Integration points
The path `sources/gcc/gcc/testsuite/gcc.dg/compat/struct-layout-1.h` participates in the `gcc.dg/compat` harness style, where multiple translation units are compiled under variant options and then compared for ABI compatibility at link or runtime.

## Risks
Attribute parsing and propagation are involved, which makes the result sensitive to front-end semantic changes. Compat tests are especially vulnerable to ABI drift because they validate layout, calling convention, and cross-translation-unit agreement rather than isolated source semantics.

## Test/build signals
Build/test signal summary: 787 source lines, 25878 bytes, attribute coverage, multi-translation-unit ABI compatibility participation.
