# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read.c

## Purpose
This file is the core libarchive read-side engine. It allocates `archive_read` objects, wires the read vtable, opens client-provided data sources, builds the filter pipeline, selects an archive format, advances entry headers and data, exposes generic data-copy and sparse-aware read helpers, and tears the read pipeline down.

## Important APIs / Data Structures
- `archive_read_new()`: allocates `struct archive_read`, initializes `ARCHIVE_READ_MAGIC`, creates the reusable `archive_entry`, and seeds the passphrase list state.
- `archive_read_open()`, `archive_read_open2()`, `archive_read_open1()`: register client callbacks/data and build the active read pipeline.
- `archive_read_set_*_callback()`, `archive_read_set_callback_data*()`, `archive_read_add_callback_data()`: configure `struct archive_read_client`, including multi-node datasets for multi-volume inputs.
- `_archive_read_next_header()`, `_archive_read_next_header2()`: enforce state transitions, skip unread payload, call the active format reader, and reset per-entry data cursors.
- `archive_read_data()`, `_archive_read_data_block()`, `archive_read_data_skip()`, `archive_seek_data()`: generic entry payload accessors layered on top of format callbacks.
- `__archive_read_register_format()` and `__archive_read_register_bidder()`: plugin registration points for format readers and filter bidders.
- Internal structures central here are `struct archive_read`, `struct archive_read_filter`, `struct archive_read_filter_bidder`, `struct archive_read_format_descriptor`, and the client dataset array inside `a->client`.

## Control Flow
- Reader setup starts in `archive_read_new()`, but the real activation happens in `archive_read_open1()`: it validates that a reader callback exists, opens the first client dataset if needed, creates the terminal `"none"` filter, runs `choose_filters()` unless filter bidding was bypassed, runs `choose_format()` if no format is preselected, enters `ARCHIVE_STATE_HEADER`, and resets the active client node to index 0.
- `choose_filters()` repeatedly asks each registered bidder to score the current stream, allocates a new `archive_read_filter` for the best bidder, and calls its `init` callback. It stops when no bidder claims the input, after verifying the pipeline by reading ahead.
- `choose_format()` iterates registered formats, lets each bid, rewinds the stream with `__archive_read_seek()` between bids when possible, and selects the highest non-zero bidder.
- Header iteration in `_archive_read_next_header2()` first forces unread data to be skipped if the caller left the previous entry in `ARCHIVE_STATE_DATA`, records the uncompressed header position, calls the format’s `read_header`, then moves the archive state to `DATA`, `EOF`, or `FATAL`.
- Data access has two layers. `archive_read_data()` is a POSIX-style copying API that repeatedly calls `archive_read_data_block()`, zero-fills sparse gaps, and copies real bytes into the caller buffer. `_archive_read_data_block()` is the zero-copy dispatch to `a->format->read_data`.
- The low-level I/O engine is `__archive_read_filter_ahead()`, `__archive_read_filter_consume()`, and `__archive_read_filter_seek()`. These functions manage copy buffers, direct client buffers, skip/seek delegation, EOF detection, and multi-volume node switching via `client_switch_proxy()`.
- Shutdown goes through `_archive_read_close()` and `_archive_read_free()`: close each filter, run optional extract cleanup, call each format cleanup hook, free bidders, wipe passphrases, release the reusable entry, and free client datasets.

## Dependencies
- Depends on public archive interfaces in `archive.h` and `archive_entry.h`, and on private internals from `archive_private.h` and `archive_read_private.h`.
- Relies on format/filter modules registered elsewhere through `__archive_read_register_format()` and `__archive_read_register_bidder()`.
- Uses standard C/POSIX memory and I/O support such as `calloc`, `malloc`, `memcpy`, `memmove`, and `SEEK_*` semantics.
- Integrates with passphrase management state initialized here but populated by `archive_read_add_passphrase.c`.

## Integration Points
- All higher-level open helpers such as `archive_read_open_fd()` ultimately funnel into `archive_read_open1()`.
- Format-specific readers implement `read_header`, `read_data`, `read_data_skip`, `seek_data`, and capability queries that this file dispatches through `a->format`.
- Filter support modules provide bidder/init/free hooks consumed by `choose_filters()`.
- Extraction helpers use `archive_read_extract_set_skip_file()` from this file to tell `archive_write_disk` which source inode/device must not be overwritten during extraction.
- Multi-volume readers integrate by populating multiple callback data nodes and optionally supplying a switch callback.

## Risks
- State handling is strict: calling header/data functions in the wrong archive state produces failures, so regressions in state transitions can break many readers at once.
- Filter bidding and format bidding both depend on seek/read-ahead behavior; small buffering changes can alter format detection or break clients that only partially support seeking.
- The multi-volume seek logic mutates `begin_position` and `total_size` lazily across dataset nodes, which is subtle and easy to break if callback semantics change.
- `archive_read_data()` assumes sparse blocks arrive in monotonically increasing order; malformed format implementations trigger `ARCHIVE_RETRY`.
- `_archive_read_free()` is responsible for many optional subsystems, so cleanup bugs can leak memory or leave callbacks/resources active.

## Test / Build Signals
- The file exports core APIs declared in `archive.h`, so successful library builds require this unit to link with all registered format/filter implementations.
- Numerous `archive_check_magic()` and `__archive_check_magic()` guards act as runtime assertions for misuse and are strong signals that tests should exercise invalid-state calls.
- Error paths are explicit and differentiated (`WARN`, `FAILED`, `FATAL`, `EOF`, `RETRY`), so behavior-focused tests can validate control-flow outcomes without relying on specific formats.
- The presence of bid/seek/read-ahead logic suggests build or regression coverage should include seekable and non-seekable inputs, sparse data, and multi-volume callback setups.
