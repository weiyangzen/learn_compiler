# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format.c

## Purpose
This file is the numeric format-dispatch table for archive writers. It translates `ARCHIVE_FORMAT_*` constants into the corresponding format-installation routine.

## Important APIs/Data Structures
- Static `codes[]` table: pairs format code integers with `archive_write_set_format_*` functions.
- `archive_write_set_format(struct archive *a, int code)`: public dispatcher.
- `__archive_write_entry_filetype_unsupported(...)`: shared helper for format implementations to report unsupported entry types consistently.

## Control Flow
- `archive_write_set_format` linearly scans the table and invokes the first matching setter.
- Unknown format codes set `EINVAL` on the archive and return `ARCHIVE_FATAL`.
- `__archive_write_entry_filetype_unsupported` maps `archive_entry_filetype()` to a human-readable error message and falls back to the raw mode when no named class fits.

## Dependencies
- Format setter declarations from `archive_write_set_format_private.h`.
- Libarchive error and entry APIs from `archive_private.h` and `archive.h`.

## Integration Points
- This is the code-path used by callers that choose a format via the generic numeric API rather than a specific setter.
- The unsupported-filetype helper is reused by concrete formats to keep diagnostics aligned across tar/cpio/ar/zip/7zip families.

## Risks
- Dispatch is table-driven and linear, so omissions or mismapped constants silently change what the generic API can select.
- The code only reports “No such format” and does not preserve fallback behavior; unsupported codes are hard failures.

## Test/Build Signals
- Any time a new writer format is added, this table and the by-name table should be updated together.
- Useful tests cover all mapped constants plus unknown-code failure and unsupported-filetype diagnostics from real format writers.
