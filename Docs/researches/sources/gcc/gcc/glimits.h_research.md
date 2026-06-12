# Research: sources/gcc/gcc/glimits.h

## Purpose
This header provides GCC's implementation of `<limits.h>` integer limit macros. It maps target-dependent compiler predefined limits onto standard names and exposes newer C23 width-related macros.

## Important APIs/Data Structures
- Character and integer limit macros: `CHAR_BIT`, `SCHAR_MIN/MAX`, `UCHAR_MAX`, `CHAR_MIN/MAX`, `SHRT_MIN/MAX`, `INT_MIN/MAX`, `LONG_MIN/MAX`, `LLONG_MIN/MAX`, and unsigned counterparts.
- Legacy GNU aliases: `LONG_LONG_MIN/MAX`, `ULONG_LONG_MAX`.
- Width macros for C23/TS 18661 such as `CHAR_WIDTH`, `INT_WIDTH`, `LLONG_WIDTH`, `BOOL_WIDTH`, `BITINT_MAXWIDTH`.
- Version macro `__STDC_VERSION_LIMITS_H__`.

## Control Flow
The file is entirely macro-driven. It undefines previous definitions, rebuilds them from compiler predefined values, and conditionally adds long long, GNU, and C23 sections depending on language mode and feature-test macros.

## Dependencies
It depends on builtin compiler limit macros such as `__CHAR_BIT__`, `__SCHAR_MAX__`, `__INT_MAX__`, `__LONG_MAX__`, `__LONG_LONG_MAX__`, `__BITINT_MAXWIDTH__`, and on feature-test macros controlling standard exposure.

## Integration Points
Like other GCC runtime headers, this is installed for user code and ties the standard header surface to target backend properties. It complements `stdint-gcc.h` by covering the traditional C limit macro namespace.

## Risks
Macro correctness is target-sensitive. Any mismatch between backend integer model and predefined limit macros will leak directly into user-visible ABI assumptions. The C23 additions also widen the test matrix significantly.

## Test/Build Signals
Preprocessing and compile tests are the primary signal, especially across 32-bit and 64-bit targets and multiple standards modes. Execution tests can sanity-check the values, but most issues appear as compile-time constant mismatches.
