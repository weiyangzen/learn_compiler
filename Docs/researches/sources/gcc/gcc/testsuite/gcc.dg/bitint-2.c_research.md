# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-2.c

## Purpose
Positive compile test for `_BitInt` typing, literal suffixes, and the usual arithmetic conversions in C23. It establishes baseline semantics for widths, signedness, and result-type selection.

## Important APIs/Data Structures
Uses `_Generic` via `expr_has_type`, many `static_assert` checks, `_BitInt` objects at widths 5, 32, 42, 43, 44, 128, and 575, plus `wb`/`uwb` literals in decimal, hex, octal, and binary forms. `constexpr int` and enum constants are used as legal width expressions.

## Control Flow
`foo` is a long sequence of compile-time assertions checking exact types and values. `bar` adds a smaller set of ordinary assignments. `main` is empty because success is entirely compile-time.

## Dependencies
Built with `-std=c23 -pedantic-errors`; optional sections depend on `__BITINT_MAXWIDTH__` and host width macros like `__CHAR_BIT__ * __SIZEOF_INT__`.

## Integration Points
Exercises parser support for `_BitInt` and literal suffixes, constant folding, `_Generic` type identity, integer promotions, mixed signed/unsigned arithmetic, and exposure of `__BITINT_MAXWIDTH__`.

## Risks
This file is broad enough that a regression in literal parsing, promotions, or constant-expression typing could trip many assertions at once. Because it encodes exact result types, even subtle frontend changes become visible.

## Test/Build Signals
Compile-only signal through `static_assert`; failures surface as rejected assertions or earlier typing/parsing diagnostics.
