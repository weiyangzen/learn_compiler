# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-69.c

## Purpose
This PR `libgcc/114755` regression validates signed remainder between a 255-bit dividend and a 65-bit negative divisor, with the result narrowed to `_BitInt(65)`. It checks that the remainder retains the correct mathematical value.

## Important APIs/Data Structures
`foo()` builds `_BitInt(255) a`, `_BitInt(65) b`, computes `_BitInt(65) r = a % b`, and returns `r`. There are no globals or aggregates.

## Control Flow
If `__BITINT_MAXWIDTH__ >= 255`, `main` calls `foo()`, stores the result in `_BitInt(65) x`, and aborts unless `x` equals `0x0404040408080808wb`.

## Dependencies
The source depends on signed wide modulo lowering and conversion of the result into a smaller signed `_BitInt`. It is a plain C23 runtime test.

## Integration Points
This is primarily a libgcc/helper arithmetic regression, with a secondary check on narrowing the remainder back to 65 bits.

## Risks
The key risks are wrong sign conventions for `%` with negative divisors and incorrect narrowing of the final remainder. Either issue changes the returned constant.

## Test/Build Signals
Success signal: `foo()` returns the expected 65-bit constant. Build signal: the test only runs on targets that support 255-bit integers.
