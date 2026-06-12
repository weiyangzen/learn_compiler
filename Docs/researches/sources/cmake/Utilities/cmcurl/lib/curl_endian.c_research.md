# Research: sources/cmake/Utilities/cmcurl/lib/curl_endian.c
## Purpose
Implements tiny helpers for reading fixed-width integers from byte buffers with explicit endianness. This keeps protocol parsers from open-coding shifts everywhere.

## Important APIs/Data Structures
The file exports `Curl_read16_le()`, `Curl_read32_le()`, and `Curl_read16_be()`. There are no custom data structures; each function performs direct byte assembly from `unsigned char *` input.

## Control Flow
Each function is a straight-line conversion with no branching. Callers supply at least two or four bytes, and the helpers combine them into host-native integer values by shifting and ORing.

## Dependencies
The implementation only depends on `curl_setup.h` and its own header. It deliberately avoids platform-endianness conditionals because the shift logic is portable.

## Integration Points
These helpers are intended for low-level binary protocol parsing elsewhere in libcurl, especially authentication or wire-format readers that need explicit little-endian or big-endian decoding.

## Risks
The functions do not validate buffer length, so correctness depends entirely on callers providing enough bytes. They also only cover the specific widths/endian combinations declared, which encourages additional helpers elsewhere if new formats are added.

## Test/Build Signals
The file has no feature guards. Its simplicity makes it a good candidate for small deterministic unit tests with known byte sequences and cross-platform expectations.
