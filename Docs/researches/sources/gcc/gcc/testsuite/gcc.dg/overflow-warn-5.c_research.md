# Research: sources/gcc/gcc/testsuite/gcc.dg/overflow-warn-5.c

## Purpose
Covers a narrow regression where returning `p & 512` from an `unsigned char` function must still trigger a conversion-overflow warning.

## Important APIs/Data Structures
- Key callable symbols: `rx_async`.

## Control Flow
This is a `compile`-only regression: GCC folds global initializers, enum values, bit-field widths, pointer initializers, or short helper functions and then matches the resulting diagnostics against inline `dg-*` expectations.

## Dependencies
- Key harness options: `-Woverflow`.

## Integration Points
- Integration point: C front-end constant-expression evaluation, overflow wording, and conversion-warning machinery.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- Overflow and conversion diagnostics are especially sensitive to folding changes and to exact language-mode rules about constant expressions.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 1 warnings.
