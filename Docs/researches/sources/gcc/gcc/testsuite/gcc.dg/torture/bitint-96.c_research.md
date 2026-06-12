# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-96.c

## Purpose
Validates C2Y integer-set semantics for `_BitInt(1)`, including literal typing, usual arithmetic conversions, unary and binary operators, interactions with larger `_BitInt` widths, and conversions to and from floating-point types.

## Important APIs/Data Structures
`expr_has_type` uses `_Generic` to make compile-time type assertions. Globals `b`, `c`, and `d` store `_BitInt(1)` state. `bar` performs 21 arithmetic/bitwise operations over `_BitInt(1)` arrays, `baz` multiplies a `_BitInt(256)` by a `_BitInt(1)`, `qux` converts floating-point inputs into `_BitInt(1)` outputs, and `corge` converts `_BitInt(1)` values back into `float`, `double`, and `long double`.

## Control Flow
`foo` is a compile-time assertion container that checks literal and expression types plus a few constant values. `main` executes a runtime sequence: it checks global initialization and unary updates, runs `bar` and compares its output array against an expected array, conditionally runs `baz` on 256-bit values, exercises float-to-`_BitInt(1)` truncation via `qux`, then verifies back-conversion through `corge`.

## Dependencies
This file depends on `_BitInt`, `_Generic`, `static_assert`, GCC `noipa`, and `__builtin_abort`. The test is compiled with `-std=c2y -pedantic-errors`, and the 256-bit path is guarded by `__BITINT_MAXWIDTH__ >= 256`.

## Integration Points
It connects front-end type rules for new C2Y integer sets with runtime lowering for one-bit arithmetic and floating-point conversion. The file is both a language-semantics test and a backend code-generation test for the smallest signed `_BitInt`.

## Risks
`_BitInt(1)` is unusually fragile because it only represents `0` and `-1`, so promotion, negation, increment/decrement, and floating conversions can all expose front-end or lowering bugs. The `baz` checks also rely on correct multiplication by the one-bit values `0` and `~0wb`.

## Test/Build Signals
DejaGnu marks this as `dg-do compile`, even though it contains a full `main` with runtime oracles. In normal harness use the strongest guaranteed signal is compilation success under C2Y; the embedded runtime assertions document the intended semantics and can be run manually if needed.
