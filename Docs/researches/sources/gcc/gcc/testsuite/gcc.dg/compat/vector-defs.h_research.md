# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/vector-defs.h

## Purpose
This file is a GCC testsuite compatibility and ABI-shape regression case for `vector-defs.h`. Its primary harness contract is directive-selected compile or runtime coverage under DejaGnu. The visible executable or macro entry surface centers on mode, vector_size.

## Important APIs/data structures
- Function-like entry points or invoked helpers: mode, vector_size.
- Typedef surface: qi, hi, si, di, sf, df, and 19 more.
- Union types: U32QI, U16HI, U8SI, U4DI, U8SF, U4DF, and 13 more.
- Attributes exercised directly: mode(QI, mode(HI, mode(SI, mode(DI, mode(SF, mode(DF, and 18 more.

## Control flow
Interesting behavior is reached through mode, vector_size. Visible control constructs include 2 `if`. Compatibility cases generally split responsibilities across paired `x`, `y`, and `main` translation units, so flow here is only one lane of a multi-file ABI check.

## Dependencies
Attribute syntax participates via mode(QI, mode(HI, mode(SI, mode(DI, mode(SF, mode(DF, and 18 more. This file depends on sibling compat sources to compare layouts, calling convention details, or by-value return behavior across compilation variants.

## Integration points
The path `sources/gcc/gcc/testsuite/gcc.dg/compat/vector-defs.h` participates in the `gcc.dg/compat` harness style, where multiple translation units are compiled under variant options and then compared for ABI compatibility at link or runtime.

## Risks
Attribute parsing and propagation are involved, which makes the result sensitive to front-end semantic changes. Compat tests are especially vulnerable to ABI drift because they validate layout, calling convention, and cross-translation-unit agreement rather than isolated source semantics.

## Test/build signals
Build/test signal summary: 90 source lines, 3035 bytes, attribute coverage, multi-translation-unit ABI compatibility participation.
