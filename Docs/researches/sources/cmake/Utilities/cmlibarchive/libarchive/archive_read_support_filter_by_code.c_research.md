# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_filter_by_code.c

## Purpose
This file maps numeric `ARCHIVE_FILTER_*` codes to the corresponding filter-registration routines. It is the read-side selector for callers that know the desired filter code ahead of time.

## Important APIs/data structures
- `archive_read_support_filter_by_code(struct archive *a, int filter_code)` is the only implementation.
- The function dispatches to `archive_read_support_filter_none`, `gzip`, `bzip2`, `compress`, `lzma`, `xz`, `uu`, `rpm`, `lzip`, `lrzip`, `lzop`, `grzip`, `lz4`, and `zstd`.
- It uses `archive_check_magic()` to enforce a new-reader state.

## Control flow
1. Validate the archive object and state.
2. `switch` on the provided filter code.
3. Return the underlying registration routine's status for recognized codes.
4. Return `ARCHIVE_FATAL` for unknown codes without setting a richer local diagnostic.

## Dependencies
- `archive.h` and `archive_private.h`.
- Link-time availability of every per-filter support routine referenced in the switch.

## Integration points
- This function is used by higher-level APIs that accept numeric filter IDs instead of symbolic registration calls.
- It complements `archive_read_support_filter_all()` by providing selective rather than bulk enablement.

## Risks
- The dispatch table is manual, so new filter codes require explicit maintenance here.
- Unknown codes return `ARCHIVE_FATAL` but the file does not add an explanatory `archive_set_error()` call, so diagnostics depend on outer layers.

## Test/build signals
- Useful regression signals are one test per supported `ARCHIVE_FILTER_*` constant plus an unknown-code path.
- Because this file is just a switchboard, its build sensitivity is mainly whether the referenced support functions are compiled into the library.
