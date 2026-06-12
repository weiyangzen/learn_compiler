# Research: sources/gcc/gcc/m2/gm2-libs/ldtoa.def

## Purpose
Declares Modula-2 interfaces for converting between strings and C `long double` values.

## Important APIs/Data Structures
Defines `Mode = (maxsignificant, decimaldigits)` and exports `strtold` plus `ldtoa`. `strtold` returns `LONGREAL` and reports malformed or too-large inputs through a `BOOLEAN` out parameter; `ldtoa` returns a formatted C string address plus decimal-point and sign metadata.

## Control Flow
No executable logic appears here. Consumers call into the matching implementation to parse or format `LONGREAL` values.

## Dependencies
Depends on `SYSTEM.ADDRESS` and on a host/runtime implementation that supports `long double` parsing and formatting.

## Integration Points
Complements `dtoa.def` for extended-precision paths in the gm2 runtime and standard libraries, especially where `LONGREAL` fidelity matters.

## Risks
`long double` size and semantics vary by target, so behavior is platform-sensitive. Like `dtoa.def`, the API exposes raw C string addresses and uses `INTEGER` for mode selection, which leaves lifetime and type discipline to callers and implementers.

## Test/Build Signals
Build signal is successful symbol/type matching for `strtold` and `ldtoa`. Useful runtime checks include parsing invalid input, overflow detection, and formatting/parsing round-trips on platforms with distinct `long double` precision.
