# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_filter_rpm.c

## Purpose
This file implements the RPM lead/header stripping filter. It is not a decompressor; instead it recognizes an RPM container, skips RPM metadata structures, and exposes the embedded cpio archive payload to later format handlers.

## Important APIs/data structures
- `struct rpm` tracks total bytes consumed, current header position/length, a 16-byte header scratch buffer, and a state machine over `ST_LEAD`, `ST_HEADER`, `ST_HEADER_DATA`, `ST_PADDING`, and `ST_ARCHIVE`.
- `rpm_bidder_bid()` checks the initial RPM lead magic, version, package type, and source/binary flag bytes.
- `rpm_bidder_init()` allocates state, sets `self->code`/`self->name`, and installs the filter vtable.
- `rpm_filter_read()` is the full parser/state machine that consumes the lead, iterates header sections, skips padding, and finally returns raw archive bytes once the first non-header section is reached.
- `rpm_limit_bytes()` safely clamps 64-bit lengths to a `size_t` request.

## Control flow
1. Registration adds bidder `rpm`.
2. Bid time validates only the lead bytes, enough to select the filter.
3. Reads begin in `ST_LEAD`, skipping the fixed 96-byte lead.
4. `ST_HEADER` accumulates a 16-byte header prelude and verifies the `0x8eade801` header magic.
5. `ST_HEADER_DATA` skips index and store content using the computed header length; `ST_PADDING` then consumes zero padding before the next header.
6. When a non-header marker is found after the first header, the filter switches to `ST_ARCHIVE` and returns either the saved 16-byte header bytes or downstream payload bytes directly.

## Dependencies
- `archive_endian.h` for big-endian header decoding.
- Core filter helpers from `archive_read_private.h`.
- No external decompression library or subprocess support is required.

## Integration points
- This filter makes RPM package payloads look like ordinary archive streams to later format readers, especially cpio handlers.
- It is one of the non-compression transforms enabled by `archive_read_support_filter_all()`.

## Risks
- State-machine correctness is crucial because the filter consumes metadata destructively before exposing payload bytes.
- Header validation after the first header changes semantics: an invalid later header is interpreted as the start of archive data, which is deliberate but subtle.
- The filter assumes RPM structural conventions like 16-byte header entries and zero padding; nonstandard variants may be rejected or misparsed.

## Test/build signals
- Useful tests include binary and source RPMs, multiple headers, invalid first-header magic, and payload handoff positioning.
- Because this is a structural filter rather than a decompressor, correct byte offsets into the embedded archive are the key signal.
