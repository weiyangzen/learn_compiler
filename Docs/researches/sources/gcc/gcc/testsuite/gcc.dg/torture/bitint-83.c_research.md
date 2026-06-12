# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-83.c

## Purpose
Derived from `bitint-16.c`, this file checks unary negation of signed `_BitInt(N)` values when stored into a wider unsigned `_BitInt(N + 7)` destination. Validation again goes through the shared extraction macro from `bitintext.h`.

## Important APIs/Data Structures
The file includes `../bitintext.h`, defines `TEST(N)` generators for `test8`, `test16`, `test32`, and optionally `test64`, `test128`, `test256`, `test512`, and uses global `volatile int y` to keep the source values non-constant in the optimizer.

## Control Flow
`main` instantiates each enabled test width, computes `_BitInt(N) x = y + N`, calls `testN(&t, x)` where `t` is `unsigned _BitInt(N + 7)`, and then passes `t` to `BEXTC` for validation. The number of generated tests depends on whether `__BITINT_MAXWIDTH__ >= 519`.

## Dependencies
The file depends on the `bitintext.h` macro harness, C23 `_BitInt`, and macro-generated helper functions.

## Integration Points
This integrates the torture suite with the extraction harness while covering negation, widening, and storage into a slightly larger unsigned type. It is effectively a parameterized ABI/representation test across several widths.

## Risks
Wrong sign handling for unary minus, bad widening, or incorrect argument/return lowering for the generated helpers would surface through the `BEXTC` checks.

## Test/Build Signals
Success signal: every generated `BEXTC(t)` check succeeds. Build signal: small-width tests always run, and larger widths are enabled only when the target max width reaches 519.
