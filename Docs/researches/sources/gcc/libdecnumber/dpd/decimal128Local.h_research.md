# Research: sources/gcc/libdecnumber/dpd/decimal128Local.h

## Purpose
This header provides small local sign-bit manipulation macros for `decimal128` values that the compiler needs but that are not part of the public decNumber API.

## Important APIs/Data Structures
It defines `decimal128SetSign`, `decimal128ClearSign`, and `decimal128FlipSign`. These macros operate directly on the sign byte, using `WORDS_BIGENDIAN` to pick byte `0` or `15`.

## Control Flow
There are no functions. Each macro performs a direct byte update: OR to set, AND with `~0x80` to clear, XOR to flip.

## Dependencies
It assumes `decimal128` is already defined and depends on `WORDS_BIGENDIAN` coming from the broader build configuration. It is included by `decimal128.h`.

## Integration Points
The header supports compiler-generated decimal128 operations that need sign twiddling without full decode/re-encode. It complements, rather than duplicates, the richer conversion logic in `decimal128.c`.

## Risks
Because these are raw byte macros, they bypass canonicality and payload interpretation entirely. They are safe only for sign-only edits on already valid decimal128 payloads.

## Test/Build Signals
The build signal is its tight inclusion guard and its comment that the helpers exist for compiler needs outside the normal package API. Validation is straightforward bit-level testing across endianness.
