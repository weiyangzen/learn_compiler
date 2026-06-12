# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-106.c

## Purpose
Runtime regression for interaction between `__builtin_stdc_first_leading_one`, `__builtin_memset`, and `_BitInt` lvalues.

## Important APIs/Data Structures
Macro `N` chooses 128 or 63, globals `_BitInt(N) g` and `int c`, function `foo(unsigned _BitInt(N + 1) z, _BitInt(N) *ret)`, and `main` that checks `c`, `g`, and `x`.

## Control Flow
`foo` computes `c` from `__builtin_stdc_first_leading_one(z << N)`, then writes five zero bytes into `g` via `__builtin_memset` and rereads the result through a cast. `main` calls `foo(0, &x)` and aborts if any observed value is nonzero.

## Dependencies
Requires `-O2` and `_BitInt` support.

## Integration Points
Exercises builtins that operate on wide integer values, aliasing through casts, and zero-initialization behavior after partial byte writes.

## Risks
The mix of wide shifts, builtins, and typed rereads can expose optimizer assumptions about object representation and memset folding.

## Test/Build Signals
Runtime signal. Success requires zero result, zero side effects, and no spurious leading-one count.
