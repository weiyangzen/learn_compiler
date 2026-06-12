# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_add_filter_b64encode.c

## Purpose
This file implements a uuencode-style base64 output filter for archive writers. Instead of compressing, it wraps streamed archive bytes into a textual `begin-base64 ...` body with fixed-width encoded lines and a terminating marker.

## Important APIs/Data Structures
- `struct private_b64encode` stores mode, output name, encoded buffer, block-size threshold, and a 57-byte hold buffer (`LBYTES`) for line-oriented encoding.
- `archive_write_add_filter_b64encode` constructs and registers the filter.
- Option handling lives in `archive_filter_b64encode_options` for `mode` and `name`.
- Runtime callbacks: `archive_filter_b64encode_open`, `archive_filter_b64encode_write`, `archive_filter_b64encode_close`, `archive_filter_b64encode_free`.
- Helpers: `la_b64_encode` performs the actual base64 emission, `atol8` parses octal mode strings.

## Control Flow
The add-filter function allocates state, seeds default mode/name, and installs callbacks. Open computes a buffer size aligned to the archive write block size, ensures string capacity, and primes the encoded stream with a `begin-base64` header line. Write first fills any partial 57-byte held block, then base64-encodes as many full 57-byte chunks as possible, storing any tail bytes back into `hold`. It flushes out `state->bs` chunks to the next filter with memmove compaction of the archive string buffer. Close emits any remaining held bytes, appends the `====` terminator, forces the archive’s last-block size to 1 so text output is not padded to binary block boundaries, and writes the final encoded buffer downstream.

## Dependencies
- Includes `archive_string.h`, `archive_write_private.h`, and shared error/private headers.
- Relies on `archive_string` growth and formatting helpers.
- Uses `__archive_write_filter` to pass encoded text to the next filter in the chain.

## Integration Points
- Available through both direct constructor calls and the code/name dispatch tables.
- Uses archive writer block-size settings from `archive_write.c` to determine flush thresholds.
- Intended for textual transport/archive workflows that need uuencode-compatible wrapping rather than compression.

## Risks
- The filter changes archive semantics from binary to textual framing; callers must ensure downstream consumers expect `begin-base64`/`====` format.
- Buffer compaction via `memmove` on every threshold flush is simple but may be less efficient for very large streams.
- `mode` parsing is permissive octal scanning and silently masks to `0777`, so malformed long strings may be partially accepted.

## Test/Build Signals
- Good regression targets are line length behavior (`LBYTES` -> 76-character base64 lines), header/footer formatting, partial-tail handling, and interaction with `bytes_in_last_block`.
- Because it uses only libarchive string helpers, portability/build risk is lower than compression filters.
- Option parsing for `mode` and `name` should be validated explicitly.
