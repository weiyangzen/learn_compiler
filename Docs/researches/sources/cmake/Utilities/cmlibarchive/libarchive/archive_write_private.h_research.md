# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_private.h

## Purpose
This internal header defines the core state model for libarchive writers: filter pipeline nodes, the top-level `archive_write` object, and internal helper declarations shared across write-format and write-filter implementations.

## Important APIs/Data Structures
- `struct archive_write_filter`: one stage in the output filter chain, with function pointers for options/open/write/flush/close/free, a `next_filter` pointer, byte counters, block settings, and state flags.
- `struct archive_write`: embeds the public `struct archive` and adds skip-file tracking, null-block cache, client callbacks, filter chain endpoints, format callback table, and passphrase state.
- Filter state constants: `ARCHIVE_WRITE_FILTER_STATE_NEW`, `OPEN`, `CLOSED`, `FATAL`.
- Internal helpers: `__archive_write_allocate_filter`, `__archive_write_output`, `__archive_write_nulls`, `__archive_write_filter`, `__archive_write_format_header_ustar`, and program-filter helpers.

## Control Flow
- The header encodes libarchive’s two major write pipelines:
- Formats populate `format_init`, `format_write_header`, `format_write_data`, `format_finish_entry`, `format_close`, and `format_free` inside `struct archive_write`.
- Filters chain through `filter_first` and `filter_last`; each stage writes into `next_filter` until the client callback layer at the end emits bytes to the actual sink.

## Dependencies
- Internal headers: `archive.h`, `archive_string.h`, `archive_private.h`.
- Older-version compatibility hook: `__archive_write_filters_free` under `ARCHIVE_VERSION < 4000000`.

## Integration Points
- Every writer-side source file in this subset depends on these structures to register format-specific behavior or to emit bytes through `__archive_write_output`.
- Program-based filters and passphrase retrieval are centralized here so concrete formats do not need to know the details of external filter processes or callback negotiation.

## Risks
- This header is a fragile internal contract: callback signatures, field ordering, and lifecycle expectations must stay synchronized across all format/filter implementations.
- Incorrect manipulation of `bytes_in_last_block`, filter state flags, or skip-file identity can break output padding, shutdown ordering, or self-archiving protection across many formats at once.

## Test/Build Signals
- The header hard-fails outside libarchive build/test contexts with `__LIBARCHIVE_BUILD` or `__LIBARCHIVE_TEST`.
- Regression coverage should focus on end-to-end writer lifecycle behavior because many errors here manifest only when multiple filters and format callbacks interact.
