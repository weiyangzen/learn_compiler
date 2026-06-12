# Research: sources/gcc/gcc/m2/pge-boot/Gldtoa.cc

## Purpose
This file provides long-double parsing and formatting support for the gm2 runtime. It mirrors the `double` dtoa module while leaning on shared helper logic from `Gdtoa.cc`.

## Important APIs/Data Structures
The exports are `ldtoa_strtold` and `ldtoa_ldtoa`. The implementation reuses external helpers `dtoa_calcmaxsig`, `dtoa_calcdecimal`, and `dtoa_calcsign`, and it uses the same two formatting modes as the `double` variant.

## Control Flow
Parsing calls `strtold` when available and falls back to `strtod` cast to `long double` otherwise, then marks failure if trailing characters remain or `errno` was set. Formatting uses `snprintf` with `%LE`, strips sign and decimal metadata via the shared dtoa helpers, and returns a heap-allocated digit string.

## Dependencies
The file includes `config.h`, `system.h`, and `gm2-libs-host.h`, and depends on the helper symbols exported by `Gdtoa.cc`. It also uses `malloc`, `snprintf`, `abort`, `errno`, `strtold`, and optionally `strtod`.

## Integration Points
`GStringConvert.cc` calls this module for long-real parsing and formatting. The shared helper dependency means `Gldtoa` and `Gdtoa` must stay behaviorally aligned.

## Risks
The fallback to `strtod` reduces precision on platforms without `strtold`. Returned buffers are heap-owned by the caller, and the manual format-string approach has the same edge-case sensitivity as `Gdtoa.cc`.

## Test/Build Signals
Tests should compare `strtold` and fallback behavior where relevant, confirm sign and decimal-point reporting, and validate the returned string contract. Link-time checks should ensure the expected dtoa helper symbols are available.
