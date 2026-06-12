# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-103.c

## Purpose
Checks conversion from a signed `_BitInt(1225)` bit-field to `unsigned _BitInt(1025)` before XORing into a 1225-bit global.

## Important APIs/Data Structures
Optional `struct S { _BitInt(512) : 98; _BitInt(1225) b : 509; } s;`, global `_BitInt(1225) a;`, and `foo` assigning `a ^= (unsigned _BitInt(1025)) s.b;`.

## Control Flow
Single statement guarded by a width gate.

## Dependencies
Requires `-std=c23 -O2` and `__BITINT_MAXWIDTH__ >= 1225` for the active path.

## Integration Points
Exercises extraction of a sub-width signed bit-field, explicit conversion to a different wide unsigned mode, and mixed-width XOR lowering.

## Risks
The sign/zero extension boundary is unusual here. A regression could mis-handle the cast or choose the wrong intermediate mode.

## Test/Build Signals
Compile-only signal.
