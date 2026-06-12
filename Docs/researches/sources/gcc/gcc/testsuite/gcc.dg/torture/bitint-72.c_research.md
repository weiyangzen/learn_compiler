# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-72.c

## Purpose
This PR `tree-optimization/116224` regression checks division ordering and side effects when a `_BitInt(N)` argument is also copied bytewise with `__builtin_memmove`. The expected arithmetic result from `900 / -15 / -15` is `4`.

## Important APIs/Data Structures
Macro `N` is `65` when supported, otherwise `63`. Global `signed char g` receives one byte from the `_BitInt` argument. `foo(signed char c, int i, _BitInt(N) b)` performs `__builtin_memmove(&g, &b, 1)` and returns `b / i / c`.

## Control Flow
`main` calls `foo(-15, -15, 900)` and aborts unless the returned value is `4`.

## Dependencies
The source depends on `_BitInt` arithmetic, bytewise memory movement from a wide scalar, and correct left-to-right evaluation of chained integer division.

## Integration Points
This reaches both scalar arithmetic optimization and builtin expansion for `memmove`, making sure the memory side effect does not disturb the value semantics of the `_BitInt` operand.

## Risks
Potential issues include reassociation of divisions, bad sign handling, or incorrect scalar addressability during the `memmove` expansion. Any of those changes the quotient or corrupts the operand use.

## Test/Build Signals
Success signal: the function returns `4` and does not abort. Build signal: the macro fallback lets the test run on targets that only support 63-bit `_BitInt`.
