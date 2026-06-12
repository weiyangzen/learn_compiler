# Research: sources/gcc/gcc/m2/pge-boot/GSFIO.h

## Purpose
This header defines a `DynamicStrings` wrapper layer over the lower-level `FIO` file API. It lets callers open files and read/write textual content without manually converting between `DynamicStrings_String` and C strings.

## Important APIs/data structures
- File-opening wrappers: `SFIO_Exists`, `OpenToRead`, `OpenToWrite`, and `OpenForRandom`.
- String I/O helpers: `SFIO_WriteS` and `SFIO_ReadS`.
- The interface bridges `DynamicStrings_String` and `FIO_File`.

## Control flow
Callers provide dynamic strings as filenames, obtain `FIO_File` handles through the wrapper functions, then read or write dynamic strings directly. `ReadS` is line-oriented according to the comments.

## Dependencies
- `GDynamicStrings.h`
- `GFIO.h`
- `stdbool.h`

## Integration points
- `GOutput` uses `SFIO_WriteS` for writing dynamic strings.
- Other bootstrap components can use these wrappers to avoid manual `DynamicStrings_string` and `DynamicStrings_Length` plumbing.

## Risks
- The header documents line-oriented `ReadS` behavior but does not say how binary data or embedded NUL characters are handled.
- Error reporting remains implicit through `FIO_File`; the wrapper itself does not declare separate status APIs.

## Test/build signals
- The interface is thin, so integration tests should focus on conversion correctness and end-of-line behavior rather than heavy internal logic.
- The random-access opener deserves dedicated coverage because it combines filename conversion with mode flags.
