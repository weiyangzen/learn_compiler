# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_filter_uu.c

## Purpose
This file implements a uuencode/base64 text-decoding filter. It scans ASCII input for `begin` or `begin-base64` headers, decodes payload lines into binary bytes, and exposes optional filename/mode metadata through `read_header`.

## Important APIs/data structures
- `struct uudecode` stores total decoded bytes, dynamic input and output buffers, a decoding state machine, parsed file mode, and decoded filename.
- Static lookup tables `ascii`, `uuchar`, `base64`, and `base64num` validate line content and map encoded characters to values.
- `get_line()` and `bid_get_line()` implement bounded ASCII line extraction for both bidding and runtime decoding.
- `uudecode_bidder_bid()` scans ahead up to `UUENCODE_BID_MAX_READ` looking for valid `begin`/`begin-base64` headers followed by plausible payload lines.
- `uudecode_bidder_init()` allocates the input/output buffers and sets initial state `ST_FIND_HEAD`.
- `uudecode_filter_read()` is the main decoder, handling line buffering, header recognition, uu/base64 decode loops, end markers, and error cases.
- `uudecode_read_header()` exports stored mode and filename into `archive_entry`.

## Control flow
1. Register bidder `uu`.
2. Bidding reads ahead line by line, looking for valid headers and at least one plausible encoded body line.
3. Initialization creates `IN_BUFF_SIZE`/`OUT_BUFF_SIZE` working buffers and resets parser state.
4. `uudecode_filter_read()` merges any previously buffered partial line with newly peeked upstream data.
5. In `ST_FIND_HEAD`, it searches for a header, records the octal mode and filename, and switches to either `ST_READ_UU` or `ST_READ_BASE64`.
6. Decode states transform each line into binary bytes until a zero-length uu line or `===` base64 terminator is seen; `ST_UUEND` then requires an `end` marker before resuming header search.
7. Non-ASCII data after some successful decoding moves the filter into `ST_IGNORE`, causing the rest of the stream to be consumed silently.

## Dependencies
- `archive_entry.h` for propagating filename/mode metadata.
- Core read/filter helpers from `archive_read_private.h`.
- No external decompression libraries are required.

## Integration points
- Like gzip, this filter can contribute entry metadata through `read_header`.
- It transforms text-wrapped binary payloads into ordinary byte streams for downstream format handlers.

## Risks
- The state machine is permissive in some places and strict in others; for example, garbage after decoded content can be silently ignored, while malformed lines before completion are fatal.
- Input buffering grows dynamically for long partial lines, bounded only by `UUENCODE_MAX_LINE_LENGTH`.
- The file mixes both uuencode and base64 parsing rules in one state machine, which raises maintenance complexity.
- Filename extraction trusts the decoded header line length and allocates directly from it.

## Test/build signals
- Strong tests should cover uu headers, base64 headers, partial-line buffering across read boundaries, mode/filename propagation, missing `end` markers, and non-ASCII data transitions.
- Bidding behavior should be validated separately from runtime decoding because it uses a different bounded-lookahead path.
