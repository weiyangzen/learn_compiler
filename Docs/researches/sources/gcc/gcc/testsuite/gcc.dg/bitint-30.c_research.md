# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-30.c

## Purpose
Runtime test for `_BitInt`-to-floating conversions, specifically whether `FE_INEXACT` and `FE_OVERFLOW` are raised at the right boundaries.

## Important APIs/Data Structures
Helper families like `testflt_135`, `testdblu_192`, and `testflt128u_575` convert signed or unsigned `_BitInt` inputs to `float`, `double`, `long double`, or `_Float128`. `check_except` validates both the numeric result and the `FE_INEXACT`/`FE_OVERFLOW` flags.

## Control Flow
`main` enumerates exact cases, nearby rounding cases, and overflow thresholds. Each `check_except` call validates the converted value along with the two floating exception flags.

## Dependencies
Requires `fenv_exceptions`, IEEE options, standard FP mantissa macros, and optional `__BITINT_MAXWIDTH__` coverage.

## Integration Points
Exercises integer-to-floating conversion code paths, exception signaling, and wide constant handling for very large `_BitInt` values.

## Risks
Conversion bugs here can be target-specific and only appear at exact transition points to infinity or the next representable floating value.

## Test/Build Signals
Runtime signal. The program aborts on any mismatch in value or exception state.
