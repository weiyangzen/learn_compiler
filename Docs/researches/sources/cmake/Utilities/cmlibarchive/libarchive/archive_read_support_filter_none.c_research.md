# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_filter_none.c

## Purpose
This file preserves the public API for enabling the "no compression" filter, but the implementation is intentionally a no-op because uncompressed input is already handled by the archive read core.

## Important APIs/data structures
- `archive_read_support_filter_none(struct archive *a)` validates the archive object and returns `ARCHIVE_OK`.
- Deprecated alias `archive_read_support_compression_none()` forwards to the filter-named function for older callers.

## Control flow
1. Validate archive magic and require `ARCHIVE_STATE_NEW`.
2. Return success without registering a bidder or mutating state.

## Dependencies
- Only `archive.h` and `archive_private.h`.

## Integration points
- Serves compatibility and symmetry with other `archive_read_support_filter_*` entry points.
- Called from `archive_read_support_filter_by_code()` when `ARCHIVE_FILTER_NONE` is requested.

## Risks
- Very low implementation risk; the main risk is caller confusion if they expect a real filter registration side effect.

## Test/build signals
- Validation is minimal: confirm it succeeds on a new reader and honors archive magic/state checks.
- The deprecated compatibility symbol remains version-gated.
