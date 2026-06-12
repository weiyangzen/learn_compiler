# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-13.c

## Purpose
Checks `__builtin_add_overflow` with wide `_BitInt(315)` operands after constraining their ranges with `__builtin_unreachable`.

## Important APIs/Data Structures
Function `foo(_BitInt(315) a, _BitInt(315) b, unsigned *c)` guards `a` and `b` with range checks and then returns `__builtin_add_overflow(a, b, c)`.

## Control Flow
The function first narrows the valid value space using two `if` checks that fall into `__builtin_unreachable()`. The final statement delegates overflow detection and result storage to the builtin.

## Dependencies
Requires `-O2 -std=c23 -pedantic-errors` and `_BitInt` support.

## Integration Points
Exercises builtin overflow typing with a very wide source type and a narrower destination pointer, plus optimizer reasoning around range checks that end in `__builtin_unreachable`.

## Risks
If GCC mis-models the builtin or the guarded ranges, it could either store an incorrect value or optimize under invalid assumptions.

## Test/Build Signals
Compile-only signal. The file should lower the builtin and reachability hints without warnings or ICEs.
