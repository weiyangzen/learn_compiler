# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_filter_zstd.c

## Purpose
This file implements zstd read-filter support. It recognizes regular zstd frames while skipping any leading skippable frames, decodes natively with libzstd when available, or falls back to `zstd -d -qq` through the generic program filter.

## Important APIs/data structures
- `struct private_data` stores the `ZSTD_DStream`, output block, total output count, and flags for whether the decoder is inside an active frame or at EOF.
- `zstd_bidder_bid()` scans past any skippable frames using zstd/LZ4 shared magic conventions, then accepts the regular zstd frame magic.
- `zstd_bidder_init()` either launches `zstd -d -qq` externally or allocates a native decoder/output buffer sized by `ZSTD_DStreamOutSize()`.
- `zstd_filter_read()` initializes the decoder at frame boundaries, pulls input with `__archive_read_filter_ahead()`, feeds `ZSTD_decompressStream()`, consumes used bytes, and tracks whether the frame is complete.
- `zstd_filter_close()` frees the `ZSTD_DStream` and output storage.

## Control flow
1. Register bidder `zstd`.
2. Bid time peeks the first bytes, skips any skippable frames up to a capped lookahead, and only succeeds if a regular zstd frame follows.
3. Native initialization creates the output block and `ZSTD_DStream`.
4. Each read fills a `ZSTD_outBuffer`; if not currently inside a frame, the code calls `ZSTD_initDStream()` first.
5. `ZSTD_decompressStream()` runs until the output block fills, upstream ends, or the frame completes.
6. End-of-input with no active frame is clean EOF; end-of-input mid-frame is reported as truncated input.

## Dependencies
- Optional libzstd via `<cm3p/zstd.h>`.
- `archive_endian.h` for little-endian magic parsing.
- External-program fallback through `__archive_read_program()`.

## Integration points
- The bidder deliberately coordinates with LZ4 by skipping shared skippable-frame records before looking for a regular zstd frame.
- Native decoding uses the same ahead/consume streaming contract as other filters, so it composes naturally with upstream source adapters.

## Risks
- Recognition depends on bounded lookahead (`64 KiB`) when many skippable frames are present; extremely unusual prefixes may not be recognized.
- EOF handling distinguishes clean end-of-stream from truncated mid-frame input, so regressions here would surface as either silent truncation or spurious hard failures.
- Runtime support falls back to an external binary when libzstd is unavailable, inheriting environment-related risk.

## Test/build signals
- Strong tests include skippable-frame prefixes, multi-frame streams, truncated mid-frame input, and native-vs-external fallback behavior.
- Build behavior changes with both `HAVE_ZSTD_H` and `HAVE_LIBZSTD`.
