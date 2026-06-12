# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-109.c

## Purpose
Runtime regression for `__builtin_stdc_first_leading_one` when the input expression involves division by a very large `_BitInt` constant.

## Important APIs/Data Structures
Global `unsigned u`, macro `N` selecting either a 129-bit or 64-bit divisor literal, function `foo` returning `__builtin_stdc_first_leading_one(u / N)`, and `main` checking the result.

## Control Flow
`foo` computes the builtin on a quotient that should be zero. `main` aborts unless `foo()` also returns zero.

## Dependencies
Requires `-O2 -fno-tree-ccp` and a `bitint` target.

## Integration Points
Exercises constant handling in division expressions feeding the standardized leading-one builtin, with some constant-propagation disabled.

## Risks
If the optimizer mishandles the wide literal or quotient range, the builtin may receive a wrong nonzero value.

## Test/Build Signals
Runtime signal through `__builtin_abort()` on nonzero output.
