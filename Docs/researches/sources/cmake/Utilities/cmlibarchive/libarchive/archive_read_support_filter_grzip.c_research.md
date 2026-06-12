# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_filter_grzip.c

## Purpose
This file adds read-filter recognition for grzip-compressed data, but only through an external decompressor process. There is no in-process grzip decoder here.

## Important APIs/data structures
- `grzip_magic[]` holds the fixed header bytes used for identification.
- `archive_read_support_filter_grzip()` registers the bidder and immediately reports a warning that grzip support uses an external program.
- `grzip_bidder_bid()` checks the magic bytes with `__archive_read_filter_ahead()`.
- `grzip_bidder_init()` delegates runtime decoding to `__archive_read_program(self, "grzip -d")` and then stamps `self->code`/`self->name`.

## Control flow
1. Register a bidder with no extra private state.
2. At bid time, verify the full magic header and return the number of matched bits.
3. If selected, spawn the external `grzip -d` program as the active filter.
4. The rest of the read lifecycle is handled by the shared program filter implementation.

## Dependencies
- `archive_read_private.h` for bidder registration and `__archive_read_program()`.
- An external `grzip` executable available at runtime.

## Integration points
- This file is a thin front-end over the generic program filter path.
- It participates in bulk enablement through `archive_read_support_filter_all()` and numeric selection through `archive_read_support_filter_by_code()`.

## Risks
- Runtime support is entirely environmental; successful compilation does not guarantee usable decompression if `grzip` is absent.
- Signature matching is simple fixed-header checking, so diagnostics for malformed streams rely on the child process once the bidder wins.

## Test/build signals
- A useful test matrix distinguishes bidder recognition from successful external-program execution.
- The unconditional `ARCHIVE_WARN` return from registration is a key behavior signal for callers that inspect support quality.
