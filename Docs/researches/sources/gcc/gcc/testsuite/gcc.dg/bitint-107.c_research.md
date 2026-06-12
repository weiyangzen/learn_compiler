# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-107.c

## Purpose
Regression test for `__builtin_mul_overflow` on a wide `_BitInt` multiplied by constant `1` with several optimization passes disabled.

## Important APIs/Data Structures
Typedef `B` to `_BitInt(129)` or `_BitInt(63)`, globals `a` and `b`, and `foo` returning `__builtin_mul_overflow(a, 1, &b)`.

## Control Flow
Single builtin call in one function.

## Dependencies
Requires `-O -fno-tree-fre -fno-tree-ccp -fno-tree-forwprop`.

## Integration Points
Exercises overflow builtin expansion for nonstandard integer modes and verifies that simplification of multiplication by one does not break the builtin path.

## Risks
The disabled passes suggest a previous transformation bug. GCC still has to preserve both the stored result and the overflow flag semantics.

## Test/Build Signals
Compile-only signal.
