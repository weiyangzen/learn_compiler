# Research: sources/gcc/gcc/m2/pge-boot/GSFIO.cc

## Purpose
This file implements `DynamicStrings`-aware wrappers around the `FIO` file API. It exists to keep bootstrap callers in the runtime string abstraction while still using the lower-level file handles.

## Important APIs/data structures
- `SFIO_Exists`, `OpenToRead`, `OpenToWrite`, and `OpenForRandom` each convert a `DynamicStrings_String` into the `(char *, length)` pair expected by `FIO`.
- `SFIO_WriteS` writes the byte contents of a dynamic string to a file and returns the original string.
- `SFIO_ReadS` reads a single line into a newly built dynamic string, consuming but not storing the newline.

## Control flow
- The open/existence wrappers are direct pass-throughs with string conversion.
- `WriteS` checks for `NULL` and, if non-NULL, writes exactly `DynamicStrings_Length(s)` bytes using `FIO_WriteNBytes`.
- `ReadS` starts from an empty dynamic string, appends characters until EOL, EOF, or file error, then consumes the newline if present and returns the accumulated string.

## Dependencies
- `GASCII.h`
- `GDynamicStrings.h`
- `GFIO.h`

## Integration points
- `GOutput` relies on `SFIO_WriteS` for dynamic-string output.
- Any bootstrap code using `DynamicStrings` can use this file as its bridge to persistent files.

## Risks
- `WriteS` ignores the returned byte count, so short writes are not surfaced.
- `ReadS` is explicitly line-oriented and therefore unsuitable for binary or embedded-NUL data.
- The wrapper is global-state free, but it inherits all error-state semantics from `FIO_File`, so callers must still inspect `FIO` status elsewhere.

## Test/build signals
- The code is intentionally thin, which makes wrapper correctness and newline consumption the main behaviors worth regression testing.
- Because the implementation uses `DynamicStrings_ConCatChar` in a loop, large-line performance is linear in appends and may matter for stress tests.
