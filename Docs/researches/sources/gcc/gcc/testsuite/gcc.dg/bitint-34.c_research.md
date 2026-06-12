# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-34.c

## Purpose
Runtime test proving that `-funsigned-bitfields` does not override the inherent signedness rules for `_BitInt` bit-fields.

## Important APIs/Data Structures
`struct S` contains `_BitInt(22)`, `signed _BitInt(22)`, and `unsigned _BitInt(22)` 7-bit fields. `main` assigns `-64` to all three and checks the stored values.

## Control Flow
Straight-line runtime test: assign to three fields, then abort if signed fields do not preserve `-64` or the unsigned field does not wrap to `64`.

## Dependencies
Requires `dg-do run { target bitint }` and `-std=c23 -funsigned-bitfields`.

## Integration Points
Exercises field signedness semantics specific to `_BitInt`, independent of the compiler option that changes plain bit-field defaults.

## Risks
A regression here would mean `_BitInt` fields are being funneled through the generic bit-field option logic instead of their own signedness rules.

## Test/Build Signals
Runtime signal through `__builtin_abort()` on mismatch.
