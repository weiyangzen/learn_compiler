# Research: sources/gcc/gcc/m2/gm2-libs/dtoa.def

## Purpose
Declares Modula-2 interfaces for converting between strings and C `double` values.

## Important APIs/Data Structures
Defines `Mode = (maxsignificant, decimaldigits)` and exports `strtod` plus `dtoa`. `strtod` returns `REAL` and reports overflow through a `BOOLEAN` out parameter; `dtoa` returns a C string address plus decimal-point and sign metadata.

## Control Flow
This file contains declarations only. Runtime behavior lives in the implementation that parses C strings or formats floating-point values according to the selected mode and digit count.

## Dependencies
Depends on `SYSTEM.ADDRESS` to pass raw C string pointers across the language boundary and on an implementation that provides the matching conversion routines.

## Integration Points
Forms the floating-point text conversion contract used by gm2 runtime or library code that needs precise string formatting/parsing without exposing C details to higher-level Modula-2 modules.

## Risks
The API returns unmanaged C string addresses, so ownership/lifetime must be defined by the implementation. The `mode` parameter is passed as `INTEGER` rather than the `Mode` enum type, which weakens type safety at the interface boundary.

## Test/Build Signals
Build success requires the implementation module to export matching symbols and types. Useful validation signals are round-trip parse/format tests, overflow handling checks, and decimal-point/sign metadata verification.
