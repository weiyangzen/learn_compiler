# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_add_filter_lzop.c

## Purpose
This file implements libarchive's `lzop` write filter. It can compress data using liblzo and emit an lzop-compatible stream, or fall back to invoking an external `lzop` executable when the library is not available.

## Important APIs/Data Structures
- `archive_write_add_filter_lzop(struct archive *)`: creates and installs the filter.
- `struct write_lzop`: owns compression level, buffers, method selection, liblzo workspace, and fallback program state.
- `archive_write_lzop_options(...)`: currently accepts `compression-level`.
- Native-path callbacks: `archive_write_lzop_open`, `archive_write_lzop_write`, `archive_write_lzop_close`, `archive_write_lzop_free`.
- Native helpers: `make_header()` builds the lzop header, `drive_compressor()` compresses one buffered block and writes block metadata.
- Static `header[]` template plus symbolic offsets such as `HEADER_METHOD`, `HEADER_LEVEL`, and `HEADER_H_CHECKSUM`.

## Control Flow
Filter creation allocates `write_lzop`, binds callbacks, and either initializes liblzo support or allocates external-program state. In native mode, `open()` maps the requested compression level to one of three LZO methods, sizes the workspace, and allocates compressed and uncompressed block buffers. `write()` accumulates input into a fixed 256 KiB uncompressed buffer; once full, it calls `drive_compressor()`. The first block causes `make_header()` to patch the template with library version, selected method/level, current time, and the computed header checksum. Each compressed block writes uncompressed size, compressed size, and Adler-32 checksum; if compression expands the data, the implementation writes the raw block instead. `close()` compresses any remaining bytes and emits a zero-size end marker. The fallback branch converts options into an `lzop` command line and uses the shared program filter helpers for open/write/close.

## Dependencies
- Compile-time gates: `HAVE_LZO_LZOCONF_H` and `HAVE_LZO_LZO1X_H`.
- Native LZO APIs: `lzo_init`, `lzo_version`, `lzo_adler32`, `lzo1x_*_compress`, and workspace-size macros.
- Time dependency: `time(NULL)` is embedded into the lzop header.
- Libarchive internals: filter allocation and downstream writes through `__archive_write_filter`.
- Fallback path: shared external-program helpers from `archive_write_private.h`.

## Integration Points
- Registers as `ARCHIVE_FILTER_LZOP` in the standard libarchive filter chain.
- Emits downstream bytes through `f->next_filter`, so it can stack with archive formats and other sinks.
- Shares the generic program-launch abstraction with other compressor fallbacks.
- Uses libarchive error reporting to surface old liblzo versions, allocation failures, and runtime compression failures.

## Risks
- Stream compatibility depends on hand-built lzop headers and block metadata; encoding mistakes would not be caught by the compiler.
- Compression-level mapping is coarse and changes algorithm family, not just a tuning number.
- The file embeds current wall-clock time in headers, so bit-for-bit reproducibility is not guaranteed.
- Fallback mode changes behavior from in-process compression to shelling out, including command availability and environment sensitivity.
- Block buffering is fixed-size and manual; corruption or truncation bugs would surface only at runtime.

## Test/Build Signals
- Build signal: when liblzo headers are missing, the file still builds but only the external-program branch is active.
- Initialization signal: native registration fails hard if `lzo_init()` fails or if the library version is older than `0x940`.
- Runtime signal: fallback registration returns `ARCHIVE_WARN` and records that an external `lzop` program is being used.
- Format signal: block writing always includes size fields and Adler-32 of uncompressed data, so compatibility tests should validate both compressed and stored-block cases plus the terminating zero block.
