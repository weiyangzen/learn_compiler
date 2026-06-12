# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-65.c

## Purpose
This PR `libgcc/114397` regression checks integer division where an unsigned 128-bit numerator is divided by signed 129-bit and 192-bit denominators, with the quotient returned as plain `int`. It ensures the sign and truncation rules are preserved across mixed signedness and widths.

## Important APIs/Data Structures
`foo(unsigned _BitInt(128) a, _BitInt(129) b)` and `bar(unsigned _BitInt(128) a, _BitInt(192) b)` are the only helpers. Each returns `a / b` converted to `int`.

## Control Flow
`main` conditionally runs three cases for `foo` and three parallel cases for `bar`. It aborts if equal-magnitude opposite-sign division does not produce `-1`, or if a slightly larger denominator does not produce `0`.

## Dependencies
The test depends on wide signed division, conversion of the quotient to `int`, and correct mixed signed/unsigned arithmetic semantics. It is built as a C23 runtime test.

## Integration Points
This exercises libgcc/helper division plus conversion back to a machine integer. It is useful for catching wrong signedness in quotient computation before the final narrowing.

## Risks
The risky point is how the compiler interprets the unsigned numerator in a signed division expression with a larger signed denominator. Using the wrong common type changes all three expected quotients.

## Test/Build Signals
Success signal: all six quotient checks pass. Build signal: the 129-bit and 192-bit sections are guarded separately.
