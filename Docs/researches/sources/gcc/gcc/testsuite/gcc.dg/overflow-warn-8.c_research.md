# Research: sources/gcc/gcc/testsuite/gcc.dg/overflow-warn-8.c

## Purpose
Exercises folded integer-overflow warnings when integer literals pass through floating-point casts, conditionals, and short-circuit boolean operators.

## Important APIs/Data Structures
- Key callable symbols: `foo`.

## Control Flow
This is a `compile`-only regression: GCC folds global initializers, enum values, bit-field widths, pointer initializers, or short helper functions and then matches the resulting diagnostics against inline `dg-*` expectations.

## Dependencies
- Source-level dependencies: `#include <limits.h>`.
- Key harness options: ` -fno-trapping-math`.

## Integration Points
- Integration point: C front-end constant-expression evaluation, overflow wording, and conversion-warning machinery.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- Overflow and conversion diagnostics are especially sensitive to folding changes and to exact language-mode rules about constant expressions.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 11 warnings.
