# Research: sources/gcc/gcc/m2/mc-boot-ch/Gldtoa.cc
## Purpose
This file provides the `long double` counterpart to `Gdtoa.cc`: parse text into `long double` and format `long double` back into Modula-2-friendly digit buffers.

## Important APIs/Data Structures
`ldtoa_strtold(void *s, bool *error)` parses a string from a typeless pointer. `ldtoa_ldtoa(long double d, int mode, int ndigits, int *decpt, bool *sign)` formats values in either significant-digit or decimal-digit mode. It reuses the `Mode` enum and imports `dtoa_calcmaxsig`, `dtoa_calcdecimal`, and `dtoa_calcsign` from `Gdtoa.cc`.

## Control Flow
Parsing uses `strtold` when available, otherwise falls back to `strtod` cast to `long double`. Formatting mirrors `Gdtoa.cc`: it prints scientific notation with `%LE`, strips sign/exponent/decimal point, computes `decpt`, and returns an allocated buffer. Unknown modes abort.

## Dependencies
Besides `config.h` and `system.h`, the file depends on `gm2-libs-host.h` feature macros such as `HAVE_STRTOLD`, libc conversion/formatting APIs, and the helper routines implemented in `Gdtoa.cc`.

## Integration Points
This module is coupled directly to `Gdtoa.cc` rather than duplicating its post-processing logic. Its exported C ABI is consumed by Modula-2 runtime code that wants host `long double` support.

## Risks
Ownership of the returned buffer is external. Precision portability depends on the host's `long double` implementation and whether `strtold` exists; the fallback path silently reduces precision by routing through `double`. Formatting assumes `%LE` is supported by the target libc.

## Test/Build Signals
Feature-guarded use of `HAVE_STRTOLD` is the main build signal. `_M2_ldtoa_init/_fini` exist for runtime registration, but there are no tests or validation code in-file.
