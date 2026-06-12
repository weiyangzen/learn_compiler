# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-1.c

## Purpose
Negative compile test for malformed `_BitInt` declarations in C23. It checks minimum widths, positive constant-expression requirements, implementation maximum-width enforcement, and invalid combinations with other type specifiers.

## Important APIs/Data Structures
Function `foo(int x)` contains a sequence of local declarations such as `_BitInt(1)`, `_BitInt(0)`, `_BitInt(-42)`, `_BitInt(4294967295ULL)`, and mixes like `long _BitInt(42)` and `_BitInt(x)`. The observable API is the set of `dg-error` diagnostics attached to those declarations.

## Control Flow
There is no runtime path. The function body is a linear declaration list where each item is supposed to fail in a distinct way during semantic analysis.

## Dependencies
Depends on `dg-do compile { target bitint }` and `-std=c23`.

## Integration Points
Exercises C frontend parsing, integer-constant-expression checking for `_BitInt` width arguments, `BITINT_MAXWIDTH` validation, and declaration-specifier conflict diagnostics.

## Risks
If GCC accepts any of these declarations, later `_BitInt` tests may run with broken assumptions about width legality or type-specifier exclusivity. Diagnostic wording also matters because the test matches specific messages.

## Test/Build Signals
Compile-only negative signal: each malformed declaration must trigger its expected error.
