# Research: sources/gcc/gcc/testsuite/gcc.dg/overflow-warn-3.c

## Purpose
Replays the constant-overflow matrix from `overflow-warn-2.c`, but under `-pedantic` so overflow in required constant expressions is downgraded to standards warnings rather than hard errors.

## Important APIs/Data Structures
- Types/classes: `s`, `e`, `error`.
- Key callable symbols: `f`, `g`, `h`, `h1`, `fuc`, `fsc`, `h2`, `fui`, `fsi`, `h2i`.

## Control Flow
This is a `compile`-only regression: GCC folds global initializers, enum values, bit-field widths, pointer initializers, or short helper functions and then matches the resulting diagnostics against inline `dg-*` expectations.

## Dependencies
- Source-level dependencies: `#include <limits.h>`.
- Key harness options: `-std=c99 -pedantic`.

## Integration Points
- Integration point: C front-end constant-expression evaluation, overflow wording, and conversion-warning machinery.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- Overflow and conversion diagnostics are especially sensitive to folding changes and to exact language-mode rules about constant expressions.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 27 warnings, 7 errors.
