# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_raw.c

## Purpose

This file implements the simplest libarchive write format: a raw byte stream that accepts exactly one regular-file entry and emits only that entry's payload. It bypasses container metadata entirely, so it is effectively a "single-file body passthrough" writer.

## Important APIs/Data Structures

- `struct raw`: one-field state object with `entries_written`, used to enforce the single-entry rule.
- `archive_write_set_format_raw()`: installs the raw writer callbacks onto `struct archive_write`.
- `archive_write_raw_header()`: validates that the entry is a regular file and that no earlier entry was written.
- `archive_write_raw_data()`: forwards bytes directly to `__archive_write_output()`.
- `archive_write_raw_free()`: releases the tiny format state object.

## Control Flow

The writer lifecycle is linear:

1. `archive_write_set_format_raw()` checks archive state, unregisters any prior format, allocates `struct raw`, and sets callback pointers.
2. `archive_write_raw_header()` runs once per entry. It rejects non-`AE_IFREG` entries and rejects a second header call after one entry has already been accepted.
3. `archive_write_raw_data()` streams payload bytes unchanged to the client write backend.
4. There is no format-specific `close` or `finish_entry`; the raw format does not add padding, trailers, or per-entry epilogues.
5. `archive_write_raw_free()` frees the state during cleanup or format replacement.

## Dependencies

- `archive_entry.h` for `archive_entry_filetype()`
- `archive_write_private.h` for `struct archive_write`, magic checking, callback slots, and `__archive_write_output()`
- libc allocation and `errno` support via platform headers

## Integration Points

- Integrates with the generic `archive_write` callback model by filling `format_write_header`, `format_write_data`, and `format_free`.
- Uses `archive_set_error()` so callers see standard libarchive diagnostics on unsupported file type or multiple-entry misuse.
- Sets `archive_format` to `ARCHIVE_FORMAT_RAW`, which higher layers can inspect for reporting.

## Risks

- The format is intentionally lossy: pathname, permissions, timestamps, and all other metadata are discarded.
- Only one entry is allowed; callers that assume archive-like multi-entry behavior will fail at the second header.
- Because no `finish_entry` hook exists, correctness depends on callers not expecting format-managed truncation, padding, or trailer emission.

## Test/Build Signals

- Header-path validation is the main behavioral signal: non-regular entries must fail with `ARCHIVE_FATAL`.
- A second accepted entry should fail deterministically.
- Data-path verification is straightforward: emitted bytes should match the input buffer exactly, with no leading header or trailing padding.
- Build-time complexity is low; this file has no optional feature macros or cross-platform string-conversion branches.
