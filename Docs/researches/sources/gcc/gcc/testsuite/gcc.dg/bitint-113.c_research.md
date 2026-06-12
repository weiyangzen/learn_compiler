# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-113.c

## Purpose
Regression test for preserving a `_BitInt` field value across helper calls and `__builtin_memcpy`, then rereading it through a saved pointer alias.

## Important APIs/Data Structures
Struct `S` with `unsigned char y` and `_BitInt(N) x`, global instance `s`, helper functions `foo`, `bar`, `baz`, and `main`, plus `__builtin_memcpy`.

## Control Flow
`main` saves `void *ptr = &s.x`, calls `baz(&s.x)`, and then passes `*(_BitInt(N) *) ptr` to `bar`. `baz` calls `foo` with `s.x` and copies `s.x` into the caller-provided destination via `memcpy`.

## Dependencies
Requires `-O2`; on x86 targets it also adds `-mavx2` via `dg-additional-options`.

## Integration Points
Exercises alias analysis, memcpy handling, field addressing inside aggregates, and preservation of wide scalar values through calls.

## Risks
This pattern is sensitive to scalar replacement and alias assumptions. A buggy optimizer could treat the saved pointer or memcpy as dead and lose the `_BitInt` value.

## Test/Build Signals
Compile-only signal.
