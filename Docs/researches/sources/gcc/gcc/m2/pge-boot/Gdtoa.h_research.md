# Research: sources/gcc/gcc/m2/pge-boot/Gdtoa.h

## Purpose
This header declares the `double` string-conversion API used by gm2 runtime components. It is the low-level surface for parsing strings into doubles and formatting doubles into digit strings plus decimal metadata.

## Important APIs/Data Structures
The key public elements are the `dtoa_Mode` enum values `dtoa_maxsignificant` and `dtoa_decimaldigits`, plus `dtoa_strtod` and `dtoa_dtoa`. `dtoa_dtoa` returns a raw `void *` pointer to allocated character storage and reports decimal-point position and sign separately.

## Control Flow
The API shape implies callers choose a mode, request a conversion, then interpret the returned digit string using the out-parameters. Parsing returns both the numeric value and a boolean-like error flag.

## Dependencies
The header depends on `stdbool.h` and the gm2 linkage macros. It hides the helper routines and all libc implementation details.

## Integration Points
This header is consumed by `StringConvert` and paired with `Gdtoa.cc`. Its out-parameter protocol is also mirrored by the long-double variant in `Gldtoa.h`.

## Risks
The `void *` return type obscures ownership and string semantics; callers must know to free the result and treat it as character storage. The mode enum values must stay aligned with the implementation’s internal switch logic.

## Test/Build Signals
Build stability depends on enum and function-signature compatibility. Runtime tests should verify the returned pointer content, decimal-point values, sign reporting, and parse-error behavior.
