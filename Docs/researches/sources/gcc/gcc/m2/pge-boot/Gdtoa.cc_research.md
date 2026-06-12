# Research: sources/gcc/gcc/m2/pge-boot/Gdtoa.cc

## Purpose
This file converts between `double` values and decimal/exponential strings for the gm2 runtime. It is a support layer for higher-level formatting utilities such as `StringConvert`.

## Important APIs/Data Structures
The public functions are `dtoa_strtod` and `dtoa_dtoa`, with helper routines `dtoa_calcmaxsig`, `dtoa_calcdecimal`, and `dtoa_calcsign`. A private enum `Mode` distinguishes significant-digit formatting from decimal-place formatting.

## Control Flow
Parsing calls `strtod`, checks that the entire string was consumed, and reports parse problems via an error out-parameter. Formatting constructs an `snprintf` format string, renders the number in exponential notation, strips sign and exponent details into a digit string, and computes the decimal-point position according to the selected mode.

## Dependencies
The file uses `config.h`, `system.h`, standard libc routines like `strtod`, `snprintf`, `malloc`, `strlen`, `memmove`, `atoi`, and `abort`, plus `errno`. It also exports empty `_M2_dtoa_init` and `_M2_dtoa_finish` hooks under `GM2`.

## Integration Points
`Gldtoa.cc` reuses this module’s helper routines for sign and decimal-point calculations, and `GStringConvert.cc` relies on the API for floating-point parsing/formatting. The returned formatted strings are heap allocated and expected to be freed by callers.

## Risks
The formatter allocates raw buffers sized by digit counts and leaves ownership to callers, so leaks are easy if the contract is missed. The code also hard-codes exponential formatting and then post-processes it manually, which makes edge cases around very large exponents or precision limits sensitive to off-by-one mistakes.

## Test/Build Signals
Tests should cover full-string parse validation, sign extraction, decimal-point placement for both modes, and freeing of returned buffers. Cross-checking with `StringConvert_LongrealToString` is useful because that module depends on the dtoa conventions.
