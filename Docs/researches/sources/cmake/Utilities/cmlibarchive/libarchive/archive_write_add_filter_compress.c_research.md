# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_add_filter_compress.c

## Purpose
This file implements the historic UNIX `compress` (`.Z`) output filter using an in-process LZW encoder. It is a self-contained compression backend rather than a wrapper around an external library.

## Important APIs/Data Structures
- `struct private_data` holds the LZW dictionary (`hashtab`, `codetab`), compression ratio checkpointing fields, current code/fcode, bit-packing state, and output buffer metadata.
- Public entry: `archive_write_add_filter_compress`.
- Compatibility alias: `archive_write_set_compression_compress`.
- Lifecycle callbacks: `archive_compressor_compress_open`, `archive_compressor_compress_write`, `archive_compressor_compress_close`, `archive_compressor_compress_free`.
- Bitstream helpers: `output_byte`, `output_code`, `output_flush`.

## Control Flow
Open allocates state/output buffer, initializes the dictionary to empty, seeds LZW parameters (`code_len = 9`, `first_free = 257`, `CLEAR = 256`), and writes the 3-byte `.Z` header (`0x1f 0x9d 0x90`). Write performs streaming LZW encoding: it seeds `cur_code` from the first byte, then for each next byte computes a hash for the `(prefix, char)` pair, probes for an existing dictionary entry, emits the previous code on miss, inserts a new code when space remains, and periodically computes compression ratio at `CHECK_GAP` intervals. If ratio stagnates, it clears the dictionary and emits `CLEAR`. `output_code` handles variable-width bit packing and grows code width when the dictionary crosses `cur_maxcode`. Close emits the final code, flushes partial packed bits, and writes any buffered output downstream.

## Dependencies
- Includes `archive_write_private.h` and generic archive/private headers.
- Uses `__archive_write_filter` for downstream writes.
- Consumes archive block-size preferences from `archive_write.c` for output buffer sizing.

## Integration Points
- Installed through direct filter setup or the generic dispatch tables.
- Operates as a standard write filter inside the filter chain from `archive_write.c`.
- Provides legacy `.Z` support without requiring an external compressor.

## Risks
- The algorithm is stateful and bit-level, so off-by-one mistakes in dictionary growth or bit flush logic would corrupt all downstream output.
- Comments say “Prime output buffer with a gzip header,” but the bytes are actually for `compress`; the misleading comment is harmless but increases maintenance risk.
- The ratio-based dictionary reset logic depends on integer arithmetic thresholds that are easy to regress subtly.

## Test/Build Signals
- Regression tests should cover small inputs, dictionary growth past width boundaries, `CLEAR` emission/reset behavior, and exact header bytes.
- Because this is a custom implementation, build success alone does not provide much confidence; golden-output tests matter.
- Compatibility entry points remain relevant for older callers until libarchive 4 cleanup.
