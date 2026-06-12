# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-98.c

## Purpose
Tests overflow builtins where the destination is `_BitInt(1)` but the source operands are full 256-bit values. It checks both the returned overflow flag and the one-bit stored result for add, subtract, and multiply.

## Important APIs/Data Structures
`foo`, `bar`, and `baz` are `[[gnu::noipa]]` wrappers around `__builtin_add_overflow`, `__builtin_sub_overflow`, and `__builtin_mul_overflow`, respectively. Each stores into `_BitInt(1) *z`, so the destination can only hold `0` or `~0wb`.

## Control Flow
`main` is gated by `__BITINT_MAXWIDTH__ >= 256`. It declares `_BitInt(1) z` and then runs a sequence of carefully chosen operand pairs that cover exact cancellation, off-by-one boundaries, obviously overflowing sums/differences, and multiplication cases like `-1 * -1`. Each call checks both the builtin boolean and the stored one-bit value.

## Dependencies
The file depends on `_BitInt`, the overflow builtins, `__builtin_abort`, `__BITINT_MAXWIDTH__`, and C2Y mode. Expensive-test skips are enabled for some optimization and LTO permutations.

## Integration Points
This directly exercises the compiler path that combines wide arithmetic, overflow classification, and conversion into the smallest possible `_BitInt` destination. It complements the larger-destination overflow tests by making the result truncation extremely aggressive.

## Risks
A compiler can fail here either by returning the wrong overflow flag or by storing the wrong canonical one-bit value after narrowing. Because the destination domain is so small, off-by-one errors are especially visible.

## Test/Build Signals
`dg-do run` means the program must execute every boundary case without hitting `__builtin_abort`. The width guard ensures the test silently skips on targets without 256-bit `_BitInt` support.
