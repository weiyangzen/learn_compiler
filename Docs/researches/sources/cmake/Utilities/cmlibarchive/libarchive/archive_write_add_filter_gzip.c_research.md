# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_add_filter_gzip.c

## Purpose
This file implements gzip compression for archive writers, supporting either in-process zlib-based deflate or a fallback external `gzip` subprocess when zlib is unavailable.

## Important APIs/Data Structures
- `struct private_data` tracks compression level, timestamp behavior, optional original filename, and either zlib stream/output buffer/CRC accounting or external-program state.
- Public constructor: `archive_write_add_filter_gzip`.
- Compatibility wrapper: `archive_write_set_compression_gzip`.
- Callbacks: `archive_compressor_gzip_options`, `archive_compressor_gzip_open`, `archive_compressor_gzip_write`, `archive_compressor_gzip_close`, `archive_compressor_gzip_free`.
- In zlib mode, `drive_compressor` pumps the deflate stream.

## Control Flow
Construction allocates state, installs callbacks, selects backend, and defaults to `Z_DEFAULT_COMPRESSION` when zlib is present. Options recognize `compression-level`, `timestamp`, and `original-filename`. In zlib mode, open sizes the output buffer, seeds CRC and stream output pointers, writes a gzip header, conditionally includes a timestamp and original filename, then initializes raw deflate with `deflateInit2(..., -15, ...)` so only the gzip framing from this file is emitted. Write updates CRC and `total_in`, points zlib at the input, and drains output through `drive_compressor`. Close finishes deflation, flushes remaining compressed bytes, appends the 8-byte gzip trailer containing CRC and uncompressed size, then calls `deflateEnd`. In no-zlib builds, open constructs a command string such as `gzip -9 -n`, write/close forward to the subprocess wrapper, and free releases program state.

## Dependencies
- Includes optional `<cm3p/zlib.h>`, `archive_string.h`, and `archive_write_private.h`.
- Uses `crc32`, `deflate`, and related zlib APIs in library mode.
- Uses external-program helpers in fallback mode.
- Pulls archive block-size preferences from the core writer.

## Integration Points
- Installed via direct API, filter-code dispatch, or filter-name dispatch.
- Works within the generic filter chain from `archive_write.c`.
- Option values such as original filename can propagate metadata from higher-level archive setup into gzip framing.

## Risks
- Backend behavior differs between zlib and external `gzip`, especially around warning/availability semantics and exact feature support.
- Original filename insertion is limited to remaining header-buffer space and silently degrades to a warning if too long.
- Timestamp option handling is tri-state (`0` default behavior, `<0` no timestamp, `>0` force timestamp); callers must understand that `value == NULL` means “disable timestamp.”
- CRC/trailer correctness is critical; any mismatch yields invalid gzip streams.

## Test/Build Signals
- Strong regression targets include header flags, timestamp behavior, original filename inclusion/truncation warning, CRC/trailer generation, and both backend modes.
- Builds with old zlib/LZ library APIs should cover the fallback formatting branches in version/reporting code as well.
- Compatibility wrapper behavior should remain exercised while pre-4.0 APIs are kept.
