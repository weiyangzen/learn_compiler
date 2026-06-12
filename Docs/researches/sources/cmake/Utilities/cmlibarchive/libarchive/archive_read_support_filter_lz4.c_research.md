# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_filter_lz4.c

## Purpose
This file implements LZ4 read-filter support for both modern framed streams and legacy block streams. It can skip shared LZ4/Zstd skippable frames, decode natively with liblz4, or fall back to an external `lz4 -d -q` process when liblz4 is unavailable.

## Important APIs/data structures
- `struct private_data` tracks the current stage machine, parsed frame flags, optional stream checksum state, output buffer sizing, deferred upstream consumption, and decoded prefix history for dependent blocks.
- `lz4_reader_bid()` distinguishes regular framed LZ4, legacy streams, and skippable frames while avoiding false positives against zstd's shared skippable-frame format.
- `lz4_filter_read()` is the stage dispatcher that selects a new stream, drains deferred consumption, and calls either `lz4_filter_read_default_stream()` or `lz4_filter_read_legacy_stream()`.
- `lz4_filter_read_descriptor()` parses the modern LZ4 frame descriptor, validates checksums with `archive_xxhash`, and sizes the output buffer according to block independence and max block size.
- `lz4_filter_read_data_block()` reads one modern block, verifies optional block checksum, handles uncompressed blocks, or decompresses via `LZ4_decompress_safe` / `LZ4_decompress_safe_usingDict`.
- `lz4_filter_read_legacy_stream()` handles legacy block framing with a fixed large output buffer.
- `lz4_filter_close()` frees checksum state and output storage.

## Control flow
1. Registration adds bidder `lz4`; support quality depends on `HAVE_LIBLZ4`.
2. Bidding walks past any skippable frames, then accepts either framed magic or legacy magic after basic descriptor checks.
3. Native initialization sets `stage = SELECT_STREAM`.
4. `lz4_filter_read()` first consumes any bytes deferred from the prior block, then either resumes the active stream state or reads a fresh magic number.
5. Modern streams parse a descriptor, then repeatedly decode blocks until a zero-size end marker switches back to `SELECT_STREAM`; optional stream checksums are verified at the end.
6. Legacy streams decode one compressed block at a time until a non-block-sized boundary pushes the filter back to stream-selection mode.

## Dependencies
- Optional liblz4 and `archive_xxhash`.
- `archive_endian.h` for little-endian field decoding.
- External-program fallback through `__archive_read_program()`.

## Integration points
- Shares skippable-frame semantics with zstd, so the bidder must cooperate with other filter bidders through careful lookahead.
- Uses `__archive_read_filter_consume()` lazily via `state->unconsumed` because some returned buffers alias upstream data for uncompressed blocks.

## Risks
- The stage machine is complex and sensitive to ordering; invalid transitions are treated as fatal internal-sequence errors.
- Block-dependence mode requires careful 64 KiB prefix maintenance, making historical-window correctness a likely regression area.
- Stream and block checksum verification can be compiled to tolerate failures when `DONT_FAIL_ON_CRC_ERROR` is defined.
- Legacy-stream detection can stop silently on malformed later data by switching back to `SELECT_STREAM` and then EOFing on unknown bytes.

## Test/build signals
- High-value tests cover framed streams with dependent and independent blocks, skippable frames, legacy streams, uncompressed blocks, checksum failures, and external fallback without liblz4.
- Build behavior varies with `HAVE_LIBLZ4` and LZ4 API version guards around dictionary-assisted decode.
- The code contains several truncation/malformed-data diagnostics that should be asserted precisely in regression tests.
