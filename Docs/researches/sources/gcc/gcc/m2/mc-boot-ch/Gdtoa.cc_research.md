# Research: sources/gcc/gcc/m2/mc-boot-ch/Gdtoa.cc
## Purpose
This file is the GNU Modula-2 bridge for `double` parsing and formatting. It wraps `strtod`, emits digit strings in two modes, and exposes empty `_M2_dtoa_init/_fini` hooks so the module can participate in the Modula-2 runtime lifecycle.

## Important APIs/Data Structures
`dtoa_strtod(const char *s, int *error)` parses a C string into `double` and reports conversion failure through `error`. `dtoa_dtoa(double d, int mode, int ndigits, int *decpt, bool *sign)` allocates and returns a digit buffer plus decimal-point position and sign. Internal helpers are `dtoa_calcmaxsig`, `dtoa_calcdecimal`, and `dtoa_calcsign`. The only local type is `enum Mode { maxsignicant, decimaldigits }`.

## Control Flow
Parsing clears `errno`, calls `strtod`, then treats trailing junk as failure. Formatting switches on `mode`: `maxsignicant` prints scientific notation with `snprintf`, strips sign and exponent/decimal point, and computes `decpt`; `decimaldigits` emits a large scientific buffer, rewrites it into a fixed-point digit sequence, and truncates according to requested decimal digits. Unsupported `mode` values abort the process.

## Dependencies
The file depends on `config.h`, `system.h`, libc routines such as `strtod`, `snprintf`, `malloc`, `atoi`, `strlen`, `memmove`, and `abort`, plus `errno`.

## Integration Points
`Gldtoa.cc` reuses its helper logic by declaring `dtoa_calcmaxsig`, `dtoa_calcdecimal`, and `dtoa_calcsign` as externs. The exported C ABI is designed for generated Modula-2 runtime code rather than direct C++ callers.

## Risks
Returned buffers are heap allocated and ownership is entirely on the caller. Precision handling is ad hoc: `decimaldigits` always formats with `MAX_FP_DIGITS`, then truncates in-place, so large requests or edge-case exponents depend on buffer sizing assumptions. The mode name `maxsignicant` is misspelled in the API and therefore baked into callers.

## Test/Build Signals
Build integration is visible through `GM2`, `extern "C"`, and the `_M2_*` lifecycle hooks. There are no assertions or self-tests in the file; the main correctness signal is successful compilation against libc formatting/parsing APIs.
