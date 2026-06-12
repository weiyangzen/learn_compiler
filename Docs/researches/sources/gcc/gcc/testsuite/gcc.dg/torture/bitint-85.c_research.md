# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-85.c

## Purpose
This file checks simple pass-through of a 1024-bit `constexpr` `_BitInt` value through an inline helper and a noipa verifier. It protects copying and comparison of very wide constant values.

## Important APIs/Data Structures
`constexpr _BitInt(1024) d` is the reference constant, global `int c` controls a dead conditional in `foo`, `foo(_BitInt(1024) b, _BitInt(1024) *r)` stores either `b` or `0`, and `bar(_BitInt(1024) y)` aborts unless `y == d`.

## Control Flow
`main` creates local `_BitInt(1024) x`, calls `foo(d, &x)`, and then `bar(x)`. Since global `c` defaults to zero, the test expects the original constant to survive unchanged.

## Dependencies
The file depends on C23/C++-style `constexpr` acceptance in this GCC test dialect, very wide `_BitInt` constant handling, and correct parameter passing of 1024-bit values.

## Integration Points
This is a lightweight regression for front-end constant materialization, copy propagation, and calling convention handling for large scalar arguments and outputs.

## Risks
Any truncation, bad by-value passing, or accidental folding of the `if (c)` path would cause `bar` to see a value different from `d`.

## Test/Build Signals
Success signal: `bar` does not call `__builtin_abort()`. Build signal: the file is enabled only with `__BITINT_MAXWIDTH__ >= 1024`.
