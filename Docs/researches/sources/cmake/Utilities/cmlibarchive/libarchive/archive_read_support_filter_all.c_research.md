# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_filter_all.c

## Purpose
This file provides the convenience API that enables every compiled-in archive read filter at once. It is a policy layer: "turn on as much decompression support as possible and do not fail just because one backend is partial or external-program-only."

## Important APIs/data structures
- `archive_read_support_filter_all(struct archive *a)` is the primary routine.
- Deprecated compatibility entry point `archive_read_support_compression_all()` forwards to the filter-named API for pre-4.0 callers.
- The implementation invokes individual registration functions for bzip2, compress, gzip, lzip, lzma, xz, uu, rpm, lrzip, lzop, grzip, lz4, and zstd.

## Control flow
1. The function verifies archive magic and that the reader is still in `ARCHIVE_STATE_NEW`.
2. It calls each per-filter support routine in a fixed order.
3. Individual registration calls are allowed to return `ARCHIVE_WARN`, especially when they only have external-program fallback.
4. The function intentionally ignores those warnings, clears any accumulated error text, and returns `ARCHIVE_OK`.

## Dependencies
- `archive.h` and `archive_private.h`.
- Every per-filter registration routine named in the body must be visible at link time.

## Integration points
- This is the canonical bulk-registration entry point used by callers that want broad decompression support before opening an archive.
- The ordered list encodes project policy about which filters are part of "all" and documents expected external-program fallback behavior.

## Risks
- Because it suppresses warnings and clears errors, callers cannot tell which specific filters were only partially enabled unless they register them individually.
- LZMA's weak signature is called out in comments, so enabling "all" can increase false-positive filter bidding risk.
- Any newly added filter must be explicitly appended here or it will not be covered by the convenience API.

## Test/build signals
- Validation should confirm the function returns `ARCHIVE_OK` even when some backends only emit `ARCHIVE_WARN`.
- Good build signals are matrix builds with and without compression libraries, ensuring error clearing leaves the archive object clean afterward.
- The deprecated compatibility symbol remains gated on `ARCHIVE_VERSION_NUMBER < 4000000`.
