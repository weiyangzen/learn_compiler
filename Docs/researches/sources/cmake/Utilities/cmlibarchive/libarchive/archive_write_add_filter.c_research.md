# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_add_filter.c

## Purpose
This file implements numeric-code-based filter selection for archive writers. It maps `ARCHIVE_FILTER_*` constants to concrete `archive_write_add_filter_*` constructor functions.

## Important APIs/Data Structures
- Static dispatch table `codes[]` pairs integer filter codes with setter functions.
- `archive_write_add_filter(struct archive *a, int code)` is the single exported routine in this file.

## Control Flow
`archive_write_add_filter` linearly scans `codes[]` until it finds a matching filter code, then invokes the corresponding setter. If no entry matches, it records `EINVAL` with message `"No such filter"` and returns `ARCHIVE_FATAL`. There is no state mutation beyond what the delegated setter performs.

## Dependencies
- Includes `archive.h` and `archive_private.h`.
- Depends on all listed filter constructor symbols being available at link time, including gzip, bzip2, compress, grzip, lrzip, lz4, lzip, lzma, uuencode, xz, and zstd variants.
- Uses `archive_set_error` from the common utility layer.

## Integration Points
- Called by higher-level APIs that accept filter codes instead of explicit filter-specific functions.
- Complements `archive_write_add_filter_by_name.c`, which performs similar dispatch by string name.
- Sits above individual filter implementations but below public writer setup flows.

## Risks
- The table is manual; adding a new filter requires updating this file, and missing/incorrect mappings fail only at runtime.
- The `ARCHIVE_FILTER_LZOP` mapping points to `archive_write_add_filter_lzip`, which looks suspicious and should be treated as a potential behavior bug unless intentional elsewhere.
- Unknown filters hard-fail rather than degrading gracefully.

## Test/Build Signals
- Dispatch-table code is simple, so targeted tests should verify that representative numeric codes land on the correct filter constructors.
- The apparent `LZOP` mapping anomaly is a strong candidate for regression coverage.
- Build failures will surface quickly if a table entry references a missing constructor symbol.
