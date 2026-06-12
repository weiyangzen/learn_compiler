# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_filter_gzip.c

## Purpose
This file implements gzip filter support. It can detect gzip streams in all builds, decode them natively with zlib when available, or fall back to an external `gzip -d` process when zlib is missing.

## Important APIs/data structures
- `peek_at_header()` parses and validates the gzip header, optional filename/comment sections, and optional header CRC presence; with zlib enabled it also records `mtime` and original filename.
- `gzip_bidder_bid()` uses `peek_at_header()` to score gzip candidates.
- Native `struct private_data` stores a `z_stream`, output block, total output count, CRC accumulator, stored metadata, and flags for stream state and EOF.
- `consume_header()` initializes the zlib inflater with raw-deflate mode after consuming the gzip header.
- `gzip_filter_read()` repeatedly inflates data from upstream, handles concatenated gzip members by re-entering `consume_header()`, and detects trailer boundaries with `consume_trailer()`.
- `gzip_read_header()` exports gzip metadata into `archive_entry`.
- `gzip_filter_close()` finalizes zlib state and frees retained filename/output buffers.

## Control flow
1. Register the bidder under the name `gzip`.
2. Bidding validates the header structure without consuming the stream.
3. Native initialization allocates state but does not enter a gzip member until the first read.
4. On first read of a member, `consume_header()` parses metadata, resets CRC state, and calls `inflateInit2(..., -15)`.
5. `gzip_filter_read()` loops over compressed input, calling `inflate()` until the output block fills or the stream ends.
6. On `Z_STREAM_END`, `consume_trailer()` finalizes the inflater, consumes the 8-byte gzip trailer, and the next loop iteration can start another member.
7. `gzip_read_header()` exposes stored mtime and filename to the current archive entry.

## Dependencies
- Optional zlib via `<cm3p/zlib.h>` gated by `HAVE_ZLIB_H`.
- `archive_entry.h` and `archive_endian.h` for metadata export and little-endian header decoding.
- External-program fallback through `__archive_read_program()`.

## Integration points
- This filter is one of the few read filters that can contribute entry metadata through `read_header`.
- It integrates with the generic filter chain for concatenated members rather than assuming a single compressed payload.

## Risks
- The file comments explicitly note trailer CRC/length verification is still TODO, so successful decoding does not prove trailer integrity.
- Header parsing allows large optional filename/comment sections up to 1 MiB each; this bounds resource use but still makes the bidder do substantial lookahead.
- Missing zlib silently changes behavior from native decoding to child-process execution, which matters for sandboxed or minimal environments.

## Test/build signals
- Important signals are metadata propagation (`mtime`, filename), concatenated gzip members, truncated-input handling, and fallback behavior without zlib.
- Trailer verification is incomplete by design, so tests should document current behavior rather than assuming full checksum enforcement.
- The deprecated compression-named alias remains gated on pre-4.0 builds.
