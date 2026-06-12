# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-126.c

## Purpose
Checks `__builtin_sub_overflow` when the destination is `unsigned _BitInt(255)` and the boolean result is consumed as either `int` or `bool`.

## Important APIs/Data Structures
Global `unsigned _BitInt(255) a`, external `baz(int)`, and functions `foo` and `bar` that store the builtin result in different scalar types before calling `baz` or assigning `a`.

## Control Flow
`foo` computes `int t = __builtin_sub_overflow(y, x, &b);`, passes `t` to `baz`, then stores `b` into `a`. `bar` uses `bool t`, stores `a = b` first, then calls `baz(t)`.

## Dependencies
Requires `-std=c23 -O2` and `__BITINT_MAXWIDTH__ >= 255`.

## Integration Points
Exercises builtin lowering with a wide unsigned destination, result-type conversion to `int` and `bool`, and sequencing around side effects.

## Risks
A regression could mis-handle the overflow flag separately from the stored wide result, or optimize away one side effect when result types differ.

## Test/Build Signals
Compile-only signal.
