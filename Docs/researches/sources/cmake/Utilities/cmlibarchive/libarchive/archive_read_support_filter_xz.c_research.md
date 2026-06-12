# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_filter_xz.c

## Purpose
This file implements three related filters: xz, raw lzma, and lzip. It supports signature bidding for all three, native decoding through liblzma when present, and external-program fallback otherwise.

## Important APIs/data structures
- `struct private_data` stores the shared `lzma_stream`, output block, total output count, EOF/in-stream flags, and lzip-specific member accounting (`crc32`, `member_in`, `member_out`, version).
- Separate bidders `xz_bidder_bid()`, `lzma_bidder_bid()`, and `lzip_bidder_bid()` recognize each format with varying confidence levels.
- `xz_lzma_bidder_init()` allocates shared decoder state and initializes either an xz stream decoder or an `lzma_alone` decoder; lzip defers initialization until header parsing.
- `lzip_init()` parses the lzip header, derives LZMA properties, consumes the header, and initializes a raw decoder with those properties.
- `xz_filter_read()` is the shared native read loop for xz/lzma/lzip, calling `lzma_code()`, consuming upstream bytes, and handling lzip member boundaries.
- `lzip_tail()` verifies lzip member trailers, including CRC32, uncompressed size, and version-1 member size, and resets state for concatenated members.
- `set_error()` translates liblzma return codes into archive errors.

## Control flow
1. Registration functions independently add bidders for xz, lzma, and lzip.
2. Bid selection checks the corresponding signature: fixed magic for xz, heuristic dictionary/uncompressed-size checks for raw lzma, and `LZIP` magic plus dictionary/version checks for lzip.
3. Native initialization allocates a `64 KiB` output block; xz/lzma initialize liblzma immediately, while lzip waits for the first read.
4. `xz_filter_read()` resets the output window, lazily runs `lzip_init()` if needed, peeks upstream bytes, and drives `lzma_code()` with `LZMA_RUN` or `LZMA_FINISH`.
5. On lzip EOF, `lzip_tail()` validates the trailer and may reset the stream for a subsequent member.
6. Close always calls `lzma_end()` and frees output/state allocations.

## Dependencies
- Optional liblzma via `<cm3p/lzma.h>`.
- `archive_endian.h` for both little-endian and signature parsing.
- External-program fallback through `__archive_read_program()` when liblzma is missing.

## Integration points
- This is a shared implementation for three public filter APIs, so changes affect xz, lzma, and lzip simultaneously.
- lzip support layers additional member/trailer validation on top of the common liblzma decode loop.

## Risks
- Raw lzma bidding is explicitly weak and called out in comments as potentially false-positive; enabling it broadly can misidentify unrelated streams.
- Lzip's custom header/property derivation and tail verification add format-specific complexity beyond plain xz/lzma decoding.
- Memory-limit behavior depends on liblzma version, with effectively unlimited decode memory on newer versions.
- Trailer/checksum enforcement can be weakened by `DONT_FAIL_ON_CRC_ERROR`.

## Test/build signals
- Key tests include xz native decode, raw lzma decode, multi-member lzip streams, trailer checksum failures, and external-program fallback without liblzma.
- Build behavior changes with both `HAVE_LZMA_H` and `HAVE_LIBLZMA`.
- The comments around lzma false positives are a direct signal that bidder-accuracy tests matter, not just decode success.
