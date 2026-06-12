# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-28.c

## Purpose
Runtime test for floating-to-`_BitInt` conversion behavior when invalid exceptions should or should not be raised. It covers signed and unsigned conversions from `float`, `double`, `long double`, and `_Float128` into widths 135, 192, and 575 when those formats exist.

## Important APIs/Data Structures
Families of helper functions such as `testflt_135`, `testdblu_192`, and `testflt128u_575` each perform one conversion and are marked `noipa`. `check_invalid` uses `<fenv.h>`, `fetestexcept`, and `feclearexcept` to validate `FE_INVALID` after each conversion.

## Control Flow
`main` is a large table of `check_invalid` calls. Each call compares the converted result against an expected `wb` or `uwb` value and simultaneously checks whether the invalid exception flag matches the case under test, including finite boundaries, infinities, NaNs, and negative-to-unsigned conversions.

## Dependencies
Depends on `<fenv.h>`, `dg-require-effective-target fenv_exceptions`, `dg-add-options ieee`, format macros like `__FLT_MANT_DIG__`, and optional `__BITINT_MAXWIDTH__` gates.

## Integration Points
Exercises floating-to-integer conversion semantics, exception-flag handling, constant folding of wide expected values, and target runtime support for IEEE floating exceptions.

## Risks
This mixes frontend constants, runtime exception state, and target FP behavior. A bug may show up only on one floating format or one `_BitInt` width boundary.

## Test/Build Signals
Primary signal is `dg-do run`. The test aborts if either the numeric conversion result or the `FE_INVALID` flag differs from the encoded expectation.
