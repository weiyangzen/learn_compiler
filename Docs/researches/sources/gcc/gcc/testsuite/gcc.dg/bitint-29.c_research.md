# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-29.c

## Purpose
Runtime test for `FE_INEXACT` on floating-to-`_BitInt` conversions. It focuses on cases that should round exactly versus values that must lose information.

## Important APIs/Data Structures
Like `bitint-28.c`, it defines helper families for float, double, long double, and `_Float128` to signed and unsigned `_BitInt` widths 135, 192, and 575. `check_inexact` validates results and probes `FE_INEXACT` through `<fenv.h>`.

## Control Flow
`main` performs many `check_inexact` calls spanning exact integers, fractional negatives near zero, and values right around mantissa boundaries. Each call couples a value check with the expected inexact-flag state.

## Dependencies
Requires `fenv_exceptions`, IEEE mode, the relevant mantissa-width macros, and optional `__BITINT_MAXWIDTH__` coverage.

## Integration Points
Exercises runtime conversion helpers, exception propagation for lossy conversions, and precise boundary handling across multiple floating formats.

## Risks
Subtle differences in rounding or library exception behavior can break only one format family. Because the test inspects both result and flag state, it catches partial fixes.

## Test/Build Signals
Runtime signal through `dg-do run`; any mismatch triggers `__builtin_abort()`.
