# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_empty.c

## Purpose
This file implements libarchive's trivial "empty file" reader. It exists to positively recognize a zero-byte input stream and expose it as `ARCHIVE_FORMAT_EMPTY` instead of letting the read pipeline treat it as an unrecognized format.

## Important APIs/data structures
- `archive_read_support_format_empty(struct archive *)`: entry point that registers the format with `__archive_read_register_format`.
- `archive_read_format_empty_bid(struct archive_read *, int)`: bidding callback. It returns a minimal positive bid only when the reader cannot look ahead even one byte, which is how it identifies an empty stream.
- `archive_read_format_empty_read_header(struct archive_read *, struct archive_entry *)`: sets `a->archive.archive_format` to `ARCHIVE_FORMAT_EMPTY`, sets the human-readable format name, and immediately returns `ARCHIVE_EOF`.
- `archive_read_format_empty_read_data(...)`: always returns `ARCHIVE_EOF`; there is no payload.
- The implementation stores no private per-format state. Registration passes `NULL` as the format data pointer.

## Control flow
`archive_read_support_format_empty` validates that the archive object is in `ARCHIVE_STATE_NEW`, then registers the format callbacks. During bidding, `archive_read_format_empty_bid` checks whether some other format already has a better bid; otherwise it calls `__archive_read_ahead(a, 1, NULL)`. If lookahead fails and no byte is available, it returns `1`, which is enough to win only when every other format also fails. Once selected, `archive_read_format_empty_read_header` marks the format and ends the archive immediately. Any later data requests also end immediately.

## Dependencies
- Core libarchive headers: `archive.h`, `archive_entry.h`, `archive_private.h`, `archive_read_private.h`.
- Internal reader services:
  - `archive_check_magic` for API-state validation.
  - `__archive_read_register_format` for format registration.
  - `__archive_read_ahead` for zero-byte detection.

## Integration points
- Integrates with the common `archive_read` format-bidding framework as a low-confidence fallback for empty inputs.
- Supplies only the bid, header, and data callbacks; all optional callbacks such as options, skip, seek, cleanup, and capabilities are left `NULL`.
- Sets user-visible format metadata through `a->archive.archive_format` and `a->archive.archive_format_name`.

## Risks
- The bid is intentionally weak. Any format that can positively identify even a degenerate header beats this reader, so correctness depends on the global bidding contract staying intact.
- The logic equates "cannot read one byte" with "empty input". If an I/O backend were to report a temporary read failure through the same path, this format could misidentify the stream, although libarchive's read-ahead layer is generally designed to distinguish fatal errors from EOF.
- Because it never emits an `archive_entry`, callers expecting at least one header callback with a populated entry must already handle immediate `ARCHIVE_EOF`.

## Test/build signals
- Build surface is small: no private allocations, no feature macros, no platform-specific branches.
- The file should compile as long as the standard libarchive reader internals are available.
- Good behavioral tests would cover:
  - empty input wins this format,
  - non-empty input does not bid positively,
  - selected reader reports `ARCHIVE_FORMAT_EMPTY` and immediate `ARCHIVE_EOF`.
