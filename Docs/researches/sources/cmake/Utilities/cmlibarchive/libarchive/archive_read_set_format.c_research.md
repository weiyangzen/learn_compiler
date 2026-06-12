# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_set_format.c

## Purpose
This file implements explicit format selection for archive readers. Instead of relying on format bidding alone, callers can request a specific format code and force the active `archive_read` object to point at the matching registered descriptor.

## Important APIs/data structures
- `archive_read_set_format(struct archive *_a, int code)` is the only exported routine in the file.
- The function relies on `archive_read_support_format_by_code()` to ensure the requested handler is registered.
- It walks `struct archive_read.formats[]` and matches the requested format against the descriptor `name` string chosen from `ARCHIVE_FORMAT_*` constants.
- Error reporting uses `archive_set_error()` on the embedded `a->archive`.

## Control flow
1. The function first delegates to `archive_read_support_format_by_code()` so the format module is available.
2. It maps `code & ARCHIVE_FORMAT_BASE_MASK` to a canonical short string such as `tar`, `zip`, `7zip`, or `rar5`.
3. If a format was already active, it downgrades the eventual status to at least `ARCHIVE_WARN`.
4. It linearly scans the registered format slots, moves `a->format` to the matching descriptor, and errors out if no matching name is present.
5. It returns the more severe of the support-registration result and the preexisting-format warning.

## Dependencies
- `archive.h`, `archive_private.h`, and `archive_read_private.h`.
- Registered format descriptors must already follow the naming conventions hardcoded in this switch statement.

## Integration points
- This function sits between public format-selection APIs and the internal format table declared in `archive_read_private.h`.
- Its correctness depends on external format modules registering names that exactly match the local string mapping.

## Risks
- The name-based lookup couples this file to registration-string conventions; a mismatched module name produces an internal-error fatal path.
- The function mutates `a->format` while scanning, so callers rely on the scan terminating correctly even in partially populated tables.
- New format constants require manual updates here; otherwise explicit format selection can lag behind supported readers.

## Test/build signals
- Useful validation signals are every supported `ARCHIVE_FORMAT_*` base code, especially aliases like `RAR_V5` and `RAW`.
- Returning `ARCHIVE_WARN` when replacing an already-selected format is a behavior worth regression coverage.
- There are no optional backends here; the main build-time signal is whether all named format modules are compiled in and register consistent names.
