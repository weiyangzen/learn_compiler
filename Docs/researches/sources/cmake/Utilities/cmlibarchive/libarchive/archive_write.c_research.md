# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write.c

## Purpose
This file implements the essential libarchive write-side core: archive object creation, write vtable installation, filter-chain construction/open/close/free, client output buffering, and the main header/data/close lifecycle for archive writers.

## Important APIs/Data Structures
- Constructor/configuration: `archive_write_new`, `archive_write_set_bytes_per_block`, `archive_write_get_bytes_per_block`, `archive_write_set_bytes_in_last_block`, `archive_write_get_bytes_in_last_block`, `archive_write_set_skip_file`.
- Filter management: `__archive_write_allocate_filter`, `__archive_write_filter`, `__archive_write_output`, `__archive_write_nulls`, `__archive_write_filters_free`.
- Open/close lifecycle: `archive_write_open2`, `archive_write_open`, internal `_archive_write_close`, `_archive_write_free`.
- Entry/data lifecycle: `_archive_write_header`, `_archive_write_finish_entry`, `_archive_write_data`.
- Filter query helpers: `_archive_filter_code`, `_archive_filter_name`, `_archive_filter_bytes`, `_archive_write_filter_count`.
- Data structures: `struct archive_none` for client-side block buffering and the static `archive_write_vtable`.

## Control Flow
`archive_write_new` allocates the writer, initializes state/vtable/default block sizes, and preallocates a null padding buffer. Filters are assembled as a linked chain with `__archive_write_allocate_filter`; opening is recursive so downstream filters open before upstream filters. `archive_write_open2` stores client callbacks, appends the terminal client filter, opens the chain, then invokes format initialization and transitions state to `ARCHIVE_STATE_HEADER`. During output, the client filter either streams directly when block size is zero or buffers/pads to block boundaries. `_archive_write_header` finishes any previous entry, rejects skip-file recursion, flushes filters at entry boundaries, invokes the format header writer, and switches to `ARCHIVE_STATE_DATA`. `_archive_write_data` delegates payload writes to the active format writer. Close/free paths finish the last entry, call the format closer, close/free filters, scrub passphrases, clear strings, and free the archive object.

## Dependencies
- Includes `archive.h`, `archive_entry.h`, `archive_private.h`, and `archive_write_private.h`.
- Depends on format-specific callbacks stored in `struct archive_write` (`format_init`, `format_write_header`, `format_write_data`, `format_finish_entry`, `format_close`, `format_free`).
- Uses generic error handling from `archive_util.c` and public wrapper dispatch from `archive_virtual.c`.

## Integration Points
- All write formats and write filters plug into this file through callback pointers and the filter chain structure.
- `archive_virtual.c` exposes this file’s vtable-backed operations as public API calls.
- Compression/filter implementations such as gzip/bzip2/compress call `archive_write_get_bytes_per_block` and feed data downstream through `__archive_write_filter`.

## Risks
- The client filter assumes callback contracts are sane; short writes are handled, but nonpositive or overrun returns become fatal quickly.
- `archive_write_set_bytes_per_block` silently ignores negative values by returning success without change, which can mask caller mistakes.
- Filter open/close state handling is central; a misbehaving filter callback can leave the chain in fatal state and poison subsequent operations.
- `archive_write_header` increments public file count earlier in the wrapper layer, so downstream failures still count as attempted entries.

## Test/Build Signals
- The file defines the core writer state machine, so integration tests for open/header/data/finish/close transitions are key.
- Blocked output, padding behavior, skip-file self-archive prevention, and filter flush-at-boundary behavior are all worth explicit regression coverage.
- Compatibility aliases and fatal-state handling suggest tests should exercise both normal and partially initialized/free-after-failure paths.
