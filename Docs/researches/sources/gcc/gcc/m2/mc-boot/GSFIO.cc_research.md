# Research: sources/gcc/gcc/m2/mc-boot/GSFIO.cc

## Purpose
`GSFIO.cc` wraps the lower-level `FIO` file API with `DynamicStrings_String` inputs and outputs, making file handling easier for translated Modula-2 code that already uses dynamic strings.

## Important APIs/Data Structures
Exports include `SFIO_Exists`, `SFIO_OpenToRead`, `SFIO_OpenToWrite`, `SFIO_OpenForRandom`, `SFIO_WriteS`, `SFIO_ReadS`, and `SFIO_GetFileName`. The module does not define persistent state.

## Control Flow
The open/existence helpers simply forward the dynamic string’s raw buffer and length to `FIO`. `SFIO_WriteS` writes the string’s bytes when `s != NULL` and returns the original string. `SFIO_ReadS` constructs an empty dynamic string, appends characters until end-of-line or EOF, then consumes the newline without storing it. `SFIO_GetFileName` wraps the C string returned by `FIO_getFileName` in a new dynamic string.

## Dependencies
This file depends on `GASCII`, `GDynamicStrings`, and `GFIO`.

## Integration Points
It is the string-friendly face of file I/O in this subset and fits naturally with modules like `GSArgs` and `GPushBackInput` that already operate on dynamic strings or runtime file handles.

## Risks
`SFIO_ReadS` repeatedly concatenates one character at a time, which is potentially quadratic for long lines. `SFIO_WriteS` ignores the number of bytes actually written. Ownership rules are caller-driven: returned dynamic strings must be freed elsewhere.

## Test/Build Signals
The module has empty init/fini hooks. Useful tests cover empty files, final lines without trailing newlines, failed opens, and large-line performance.
