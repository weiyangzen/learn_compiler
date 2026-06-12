# Research: sources/gcc/gcc/m2/mc-boot/GSFIO.h

## Purpose
`GSFIO.h` publishes the dynamic-string file I/O wrappers implemented in `GSFIO.cc`.

## Important APIs/Data Structures
The API combines `DynamicStrings_String` with `FIO_File`, exposing existence checks, open modes, line-oriented read/write helpers, and filename extraction.

## Control Flow
No executable logic is present. The design separates file-handle acquisition from line-oriented string transport.

## Dependencies
It includes `GDynamicStrings.h` and `GFIO.h` in addition to the generated boilerplate.

## Integration Points
Callers that already traffic in dynamic strings can avoid manual `char *` conversion by using this header. It is especially relevant to source-processing tools and wrappers around `FIO`.

## Risks
The declarations do not capture ownership of returned strings or error-reporting strategy for I/O failures. That behavior is left to the implementation and underlying `FIO`.

## Test/Build Signals
As a declaration-only header, the main build signal is clean linkage with `GSFIO.cc` and the underlying `FIO` runtime.
