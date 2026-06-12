# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-33.c

## Purpose
Checks that `<limits.h>` does not expose `BITINT_MAXWIDTH` in older C17 mode.

## Important APIs/Data Structures
Includes `<limits.h>` and uses a single `#ifdef BITINT_MAXWIDTH` guard that triggers `#error` if the macro is present.

## Control Flow
Preprocessor-only test with no functions.

## Dependencies
Built with `-std=c17`.

## Integration Points
Protects the standards boundary for header macro exposure.

## Risks
Accidentally defining `BITINT_MAXWIDTH` in pre-C23 modes would leak a feature macro outside its intended language version.

## Test/Build Signals
Compile-only signal. Success means the `#error` never fires.
