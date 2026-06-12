# Research: sources/gcc/gcc/m2/pge-boot/GStrCase.cc

## Purpose
This file implements simple ASCII-only case conversion helpers for strings and individual characters. It is a utility module for bootstrap code that wants deterministic, locale-independent text handling.

## Important APIs/Data Structures
The public functions are `StrCase_StrToUpperCase`, `StrCase_StrToLowerCase`, `StrCase_Cap`, and `StrCase_Lower`. There is no persistent state; each string routine copies the unbounded-array input into a local stack buffer before processing.

## Control Flow
Whole-string conversion computes the source length with `StrLib_StrLen`, then walks each byte until NUL or destination capacity is reached, applying `Cap` or `Lower`. Character conversion is a single range check and ASCII offset arithmetic.

## Dependencies
The implementation uses `GASCII.h` for `ASCII_nul` and `GStrLib.h` for string length. It also relies on `memcpy` to materialize local copies of Modula-2 unbounded arrays.

## Integration Points
`bnflex` and other text-processing code can use this module to normalize reserved words or identifiers without pulling in locale-sensitive libc case APIs. The header provides a small, stable utility surface.

## Risks
Behavior is strictly limited to ASCII `A`-`Z` and `a`-`z`, so non-ASCII characters pass through unchanged. The use of stack-allocated local copies tied to `_a_high` also means very large source buffers could increase stack pressure.

## Test/Build Signals
Simple tests can cover mixed-case strings, truncation when the destination is shorter, and pass-through for punctuation and digits. Build-wise, the module is self-contained once `GASCII` and `GStrLib` are available.
