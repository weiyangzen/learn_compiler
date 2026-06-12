# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-32.c

## Purpose
Validates exposure and enforcement of `BITINT_MAXWIDTH` from `<limits.h>` in C23 mode.

## Important APIs/Data Structures
Includes `<limits.h>`, uses `#error` checks to require `BITINT_MAXWIDTH` and ensure it is at least `ULLONG_WIDTH`, then declares `_BitInt(BITINT_MAXWIDTH)` and intentionally invalid `_BitInt(BITINT_MAXWIDTH + 1)`.

## Control Flow
Pure compile-time test combining preprocessor validation and one expected semantic error.

## Dependencies
Requires `-std=c23` and `bitint` support.

## Integration Points
Exercises header macro exposure and width-limit checking between the preprocessor and the C frontend.

## Risks
If `BITINT_MAXWIDTH` is missing or inconsistent with the frontend limit, user code cannot reason correctly about supported `_BitInt` widths.

## Test/Build Signals
Compile-only signal: the macro checks must pass and the width-plus-one declaration must fail.
