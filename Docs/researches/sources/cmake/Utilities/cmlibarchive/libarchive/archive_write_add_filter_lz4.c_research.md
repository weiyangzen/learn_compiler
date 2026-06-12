# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_add_filter_lz4.c

## Purpose
This file registers libarchive's LZ4 output filter for archive writers. It configures either an in-process LZ4 frame encoder or, when the library is unavailable, an external `lz4` program wrapper. The implementation is responsible for translating libarchive write callbacks into LZ4-framed output with optional block and stream checksums.

## Important APIs/Data Structures
- `archive_write_add_filter_lz4(struct archive *)`: allocates and registers the filter.
- `struct private_data`: stores filter options, stream state, buffers, checksumming state, and either native LZ4 state or external-program state.
- `archive_filter_lz4_options(...)`: handles `compression-level`, `stream-checksum`, `block-checksum`, `block-size`, and `block-dependence`.
- Native-path callbacks: `archive_filter_lz4_open`, `archive_filter_lz4_write`, `archive_filter_lz4_close`, `archive_filter_lz4_free`.
- Native helpers: `lz4_write_stream_descriptor`, `lz4_write_one_block`, `drive_compressor`, `drive_compressor_independence`, `drive_compressor_dependence`.
- External fallback hooks: `__archive_write_program_allocate/open/write/close/free`.
- Output framing helpers: `archive_le32enc` and `__archive_xxhash`.

## Control Flow
`archive_write_add_filter_lz4()` allocates filter state, installs callbacks, and chooses between the compiled LZ4 path and an external-program fallback. On the native path, `open()` sizes input/output buffers according to LZ4 block settings and archive block size. The first `write()` emits the LZ4 frame header, updates total input accounting, accumulates input into full blocks, compresses each block, and flushes accumulated output to `f->next_filter` once the buffered output reaches the chosen block boundary. `close()` flushes any remaining partial block, writes the end-of-stream marker, optionally appends the stream checksum, and pushes the final bytes downstream. `free()` tears down LZ4 stream objects, buffers, and xxHash state. On the fallback path, `open/write/close` simply translate options into a command line and stream bytes through the generic external-program helper.

## Dependencies
- Compile-time feature gates: `HAVE_LZ4_H`, `HAVE_LZ4HC_H`, `HAVE_LIBLZ4`, and LZ4 version macros.
- Native compression APIs: `LZ4_compress_*`, `LZ4_createStream*`, `LZ4_loadDict*`, `LZ4_saveDict*`, and high-compression variants when available.
- Checksumming: `archive_xxhash.h` via `__archive_xxhash`.
- Libarchive internals: `__archive_write_allocate_filter`, `__archive_write_filter`, `archive_write_get_bytes_per_block`, `archive_set_error`.
- Fallback execution path: program-filter helpers declared in `archive_write_private.h`.

## Integration Points
- Attaches to libarchive's filter chain through `struct archive_write_filter`.
- Uses `f->next_filter` for all downstream writes, so it composes with format writers and later filters.
- Shares the generic external-program infrastructure with other fallback compressors.
- Consumes archive-level block-size preferences to reduce downstream write fragmentation.

## Risks
- Behavior changes materially with compile-time LZ4 availability and version; the reportable API is stable, but compression semantics and performance differ.
- High-compression mode is rejected when `HAVE_LZ4HC_H` is absent.
- Dependent-block mode maintains a 64 KiB dictionary window and has more stateful edge cases than independent blocks.
- Native code manually manages multiple buffers and stream objects; buffer sizing or partial-flush bugs would corrupt the LZ4 frame.
- Fallback mode only warns during filter registration, so callers can silently run through an external tool instead of the embedded library.

## Test/Build Signals
- Build signal: native support exists only when LZ4 headers and sufficient version macros are present; otherwise the file compiles the external-program branch.
- Option-validation signal: unsupported option values typically return `ARCHIVE_WARN`, while impossible native configurations can return `ARCHIVE_FATAL`.
- Runtime signal: fallback registration sets an error string indicating `"Using external lz4 program"` and returns `ARCHIVE_WARN`.
- Structural signal: the file explicitly emits LZ4 frame magic, descriptor bytes, block headers, end marker, and optional checksums, so interoperability testing should focus on frame conformance and fallback equivalence.
