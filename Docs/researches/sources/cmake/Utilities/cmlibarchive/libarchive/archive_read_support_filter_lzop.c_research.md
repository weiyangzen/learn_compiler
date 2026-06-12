# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_filter_lzop.c

## Purpose
This file implements lzop read-filter support. It can recognize lzop headers in all builds, decode natively with liblzo when available, and otherwise use an external `lzop -d` program.

## Important APIs/data structures
- `struct read_lzop` stores output buffer ownership, stream flags, compressed/uncompressed sizes, block checksums, deferred upstream consumption, and stream EOF state.
- `lzop_bidder_bid()` checks the fixed lzop magic header.
- `consume_header()` parses the lzop file header, validates version/method/level fields, computes either CRC32 or Adler32 over the header bytes, and records per-stream flags.
- `consume_block_info()` parses each block header, lengths, and per-block checksum fields.
- `lzop_filter_read()` handles deferred consumption, stream-start detection, buffer resizing, optional direct passthrough for uncompressed blocks, native `lzo1x_decompress_safe()` decode, and checksum validation.
- `lzop_filter_close()` releases the dynamic output buffer and state.

## Control flow
1. Register the bidder and advertise either native or external-program support.
2. At bid time, accept streams only when the full magic header matches.
3. Native initialization allocates only the lightweight state; buffers grow on demand to the current block's uncompressed size.
4. The first read of a stream runs `consume_header()`, then each block runs `consume_block_info()`.
5. A zero uncompressed block size marks end-of-stream and resets `in_stream` so concatenated streams can be consumed later.
6. Data blocks are either returned directly when already uncompressed or decompressed into the owned output buffer and checksum-verified.

## Dependencies
- Optional liblzo plus zlib or libarchive CRC helpers for checksum calculation.
- `archive_endian.h` and `archive_read_private.h`.
- External fallback through `__archive_read_program()`.

## Integration points
- Uses libarchive's ahead/consume API carefully because some blocks are returned directly from upstream and must only be consumed on the next call via `unconsumed_bytes`.
- Supports both CRC32 and Adler32 variants according to the lzop header flags.

## Risks
- Header parsing is dense and version-sensitive; unsupported methods, levels, or extra fields surface as hard format failures.
- Large block sizes trigger reallocations up to `MAX_BLOCK_SIZE` (`64 MiB`), which is valid but nontrivial memory pressure.
- Checksum behavior depends on `DONT_FAIL_ON_CRC_ERROR`, so integrity enforcement is compile-time configurable.
- Direct passthrough for uncompressed blocks makes upstream-consumption ordering important.

## Test/build signals
- Good coverage includes header checksum validation, compressed and uncompressed blocks, stream concatenation, truncated inputs, and checksum failures.
- Build behavior changes materially depending on whether liblzo and zlib are present.
