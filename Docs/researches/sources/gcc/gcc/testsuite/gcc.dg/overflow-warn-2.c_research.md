# Research: sources/gcc/gcc/testsuite/gcc.dg/overflow-warn-2.c

## Purpose
Exercises constant-expression overflow diagnostics under `-Wtraditional-conversion` and `-fpermissive`, covering enumerators, bit-fields, pointer initializers, switch labels, and prototype conversions.

## Important APIs/Data Structures
- Types/classes: `s`, `e`, `error`.
- Key callable symbols: `f`, `g`, `h`, `h1`, `fuc`, `fsc`, `h2`, `fui`, `fsi`, `h2i`.

## Control Flow
This is a `compile`-only regression: GCC folds global initializers, enum values, bit-field widths, pointer initializers, or short helper functions and then matches the resulting diagnostics against inline `dg-*` expectations.

## Dependencies
- Source-level dependencies: `#include <limits.h>`.
- Key harness options: `-std=c99 -fpermissive -Wtraditional-conversion`.

## Integration Points
- Integration point: C front-end constant-expression evaluation, overflow wording, and conversion-warning machinery.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- Overflow and conversion diagnostics are especially sensitive to folding changes and to exact language-mode rules about constant expressions.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 35 warnings, 5 errors.
