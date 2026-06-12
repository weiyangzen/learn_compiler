# Research: sources/gcc/libgcc/config/arc/ieee-754/ordsf2.S

## Purpose
Implements `__ordsf2`, the single-precision ordered predicate helper for ARC soft-float code. It reports whether neither operand is NaN.

## Important APIs/Data Structures
Exports hidden function `__ordsf2`, takes inputs in `r0` and `r1`, and returns through the carry flag. NaN detection uses inline bit masks for the 8-bit exponent and fraction field.

## Control Flow
The routine checks the first operand for NaN and then the second, returning immediately after the second test. There is no normal numeric comparison because only ordered-versus-unordered classification is needed.

## Dependencies
Includes `arc-ieee-754.h` and relies on raw ARC condition codes for its interface. It pairs semantically with `uneqsf2.S`.

## Integration Points
Included from `lib1funcs.S` to support GCC predicates that ask whether two floats are ordered. It is one of the smallest members of the ARC compare-helper set.

## Risks
The flag-only interface is subtle, and the function name alone does not explain that carry, not an integer result, is the observable output. Any attempt to fold it into a larger compare helper would need to preserve exact NaN-flag behavior.

## Test/Build Signals
The debug harness compares against `__unordsf2_c` with inverted logic. Validation should include normal numbers, infinities, zero, and NaNs in either operand.
