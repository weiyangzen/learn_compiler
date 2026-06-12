# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_cpio.c

## Purpose
This file defines libarchive’s default meaning of “cpio” for writer selection.

## Important APIs/Data Structures
- `archive_write_set_format_cpio(struct archive *_a)`: the only symbol in the file.

## Control Flow
- The function simply forwards to `archive_write_set_format_cpio_odc`, making POSIX odc the default cpio writer variant.

## Dependencies
- `archive_write_set_format_cpio_odc` declared elsewhere.
- Minimal includes: `archive_platform.h` and `archive.h`.

## Integration Points
- The generic numeric and extension dispatchers point `ARCHIVE_FORMAT_CPIO` and `.cpio` here, so this wrapper defines the project-wide default cpio dialect.

## Risks
- The default is policy, not mechanism; changing it would alter interoperability characteristics for every caller that asks for generic “cpio”.

## Test/Build Signals
- A small but important dispatch test should verify that generic cpio selection produces the odc writer and not newc or binary variants.
