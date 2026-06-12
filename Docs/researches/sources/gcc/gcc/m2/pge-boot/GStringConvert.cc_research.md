# Research: sources/gcc/gcc/m2/pge-boot/GStringConvert.cc

## Purpose
This file is the main numeric/string conversion utility for the bootstrap runtime. It converts integers and floating-point values to and from `DynamicStrings_String`, and also implements decimal-place and significant-figure rounding helpers.

## Important APIs/Data Structures
The exported surface is broad: integer/cardinal/long/short conversions in both directions, convenience wrappers such as `stoi` and `ctos`, floating-point parsers `StringConvert_StringToLongreal`, `stor`, `stolr`, formatter `StringConvert_LongrealToString`, and rounding helpers `StringConvert_ToSigFig` and `StringConvert_ToDecimalPlaces`. Internally it relies heavily on `DynamicStrings_String` plus helpers like `IsDecimalDigitValid`, `IsHexidecimalDigitValid`, `doDecimalPlaces`, `doSigFig`, and `carryOne`.

## Control Flow
Integer-to-string paths are mostly recursive: they peel off higher-base digits until a single digit remains, then rebuild the string with optional sign and padding. String-to-integer paths trim leading whitespace, parse optional leading signs where supported, and then accumulate digits while the base-specific validation helpers succeed; floating-point parsing delegates to `ldtoa_strtold`, while floating-point formatting delegates to `ldtoa_ldtoa` and then re-inserts the decimal point and padding before optional rounding/truncation.

## Dependencies
This module depends on `Glibc.h`, `Glibm.h`, `GM2RTS.h`, `GDynamicStrings.h`, `Gldtoa.h`, and `Gdtoa.h`, plus standard C headers. Assertions route through `M2RTS_ErrorMessage`, and heap ownership for temporary dtoa strings is handled with `libc_free`.

## Integration Points
This is a central utility module for any bootstrap code that needs textual numeric interchange. It bridges gm2 dynamic strings to the lower-level dtoa/ldtoa wrappers and libc numeric parsing behavior.

## Risks
There are several correctness concerns visible in the implementation: `rtos` and `lrtos` are stubbed out with unconditional `M2RTS_HALT(-1)`, some long and short digit-accumulation helpers multiply by `base + digit` instead of the expected `base` then `+ digit`, and `maxprecision` in `StringConvert_LongrealToString` is only set on one branch. The file is also large and manual, so off-by-one and ownership bugs are plausible around dynamic-string slicing and rounding.

## Test/Build Signals
This module needs broad conversion coverage: signed and unsigned integers across bases, boundary values like `INT_MIN`, floating-point parse/format round-trips, and decimal/significant-figure rounding cases. Link success also depends on compatible `DynamicStrings`, `ldtoa`, and runtime error-reporting implementations.
