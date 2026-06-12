# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_add_filter_xz.c

## Purpose
This file provides libarchive write filters for XZ, LZMA-alone, and LZIP output. A shared implementation maps libarchive filter callbacks onto liblzma encoders, with per-format differences handled by filter code and stream initialization.

## Important APIs/Data Structures
- Public registration functions: `archive_write_add_filter_xz`, `archive_write_add_filter_lzma`, `archive_write_add_filter_lzip`.
- Legacy compatibility setters for API versions below 4.0.0.
- `struct private_data`: owns compression level, thread count, `lzma_stream`, filter definitions, options, counters, output buffer, and LZIP CRC state.
- `common_setup(...)`: allocates and initializes shared filter state.
- `archive_compressor_xz_options(...)`: handles `compression-level` and `threads`.
- `archive_compressor_xz_open/write/close/free`: lifecycle callbacks.
- `archive_compressor_xz_init_stream(...)`: selects the correct liblzma encoder and writes the LZIP header when needed.
- `drive_compressor(...)`: central streaming loop around `lzma_code()`.
- `option_values[]`: LZIP-specific preset table for dictionary size, nice length, and match finder.

## Control Flow
Each add-filter function allocates a filter, calls `common_setup()`, and sets a distinct filter code/name. At open time, the file allocates the compression buffer, configures either LZMA1 or LZMA2 filter parameters, and initializes the liblzma stream according to the selected format: XZ uses `lzma_stream_encoder` or multithreaded `lzma_stream_encoder_mt`, LZMA uses `lzma_alone_encoder`, and LZIP emits a custom 6-byte header before using `lzma_raw_encoder`. On each write, the code updates `total_in`, maintains CRC32 for LZIP, sets `next_in/avail_in`, and calls `drive_compressor()` in non-finishing mode. That loop feeds `lzma_code()`, flushing complete output blocks to `f->next_filter` whenever the output buffer fills. `close()` runs a finishing pass, flushes the final bytes, appends the LZIP trailer when applicable, and ends the liblzma stream. `free()` releases the compressed buffer and state.

## Dependencies
- Compile-time gate: `HAVE_LZMA_H`; without it, the file only exposes fatal stubs saying compression is unsupported.
- Native liblzma APIs: `lzma_lzma_preset`, `lzma_stream_encoder`, `lzma_stream_encoder_mt`, `lzma_alone_encoder`, `lzma_raw_encoder`, `lzma_code`, `lzma_crc32`, `lzma_memusage`, `lzma_end`.
- Archive internals: `__archive_write_allocate_filter`, `__archive_write_filter`, `archive_write_get_bytes_per_block`, `archive_set_error`, endian helpers.
- Thread-count autodetection for `threads=0` depends on `lzma_cputhreads()` when multithread support is compiled in.

## Integration Points
- One implementation backs three filter IDs: `ARCHIVE_FILTER_XZ`, `ARCHIVE_FILTER_LZMA`, and `ARCHIVE_FILTER_LZIP`.
- Buffer writes are pushed through `f->next_filter`, so the compressor stays format-agnostic relative to the archive payload.
- LZIP support is custom enough to embed its own header/trailer logic inside this shared file instead of delegating to liblzma container helpers.

## Risks
- The file multiplexes three similar-but-different formats, so regressions in shared setup can break multiple codecs at once.
- LZIP correctness depends on custom dictionary-size encoding, header bytes, CRC accounting, and trailer layout.
- Threading behavior for XZ is conditional on liblzma build features and option values, which can create platform-specific performance and memory differences.
- The code contains an `if (ret == LZMA_OK)` check after `archive_compressor_xz_init_stream()` even though that helper returns libarchive-style statuses; it works because `ARCHIVE_OK` is zero, but it is a cross-convention subtlety worth noticing.

## Test/Build Signals
- Build signal: unsupported builds compile stub functions that always report fatal "not supported" errors.
- Option-validation signal: bad `compression-level` or unparsable `threads` values return `ARCHIVE_WARN`.
- Runtime signal: `drive_compressor()` maps `LZMA_MEMLIMIT_ERROR` and other `lzma_code()` failures into archive errors with explicit status reporting.
- Coverage signal: tests should distinguish XZ, LZMA-alone, and LZIP because stream initialization and trailer behavior diverge materially.
