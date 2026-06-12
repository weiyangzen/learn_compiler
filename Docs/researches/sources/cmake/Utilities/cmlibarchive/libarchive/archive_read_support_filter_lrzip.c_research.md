# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_filter_lrzip.c

## Purpose
This file adds lrzip detection and decompression support through an external program only. It verifies the lrzip header well enough to identify the stream and then runs `lrzip -d -q`.

## Important APIs/data structures
- `LRZIP_HEADER_MAGIC` and `LRZIP_HEADER_MAGIC_LEN` define the fixed signature.
- `archive_read_support_filter_lrzip()` registers a bidder named `lrzip` and returns `ARCHIVE_WARN` because native decoding is not implemented.
- `lrzip_bidder_bid()` checks the header magic, validates that the major version byte is zero, and constrains the minor version to supported ranges `6..10`.
- `lrzip_bidder_init()` delegates to `__archive_read_program(self, "lrzip -d -q")` and stamps the filter code/name.

## Control flow
1. Register the bidder.
2. During bidding, inspect the first six bytes and reject unsupported version combinations.
3. When the bidder wins, spawn the external lrzip decompressor.
4. Subsequent reads are serviced by the generic program-filter implementation.

## Dependencies
- `archive_read_private.h` and the shared program-filter support.
- A usable `lrzip` binary in the runtime environment.

## Integration points
- Participates in the shared bidder chain and reuses the standard external-program filter implementation.
- Included in both bulk filter enablement and filter-by-code selection.

## Risks
- All actual decompression is delegated externally, so runtime portability depends on the host environment rather than the build alone.
- Version-range checks are intentionally narrow; newer lrzip variants may require source updates before they are recognized.

## Test/build signals
- Tests should separate recognition accuracy from child-process availability.
- The unconditional warning return from registration is expected and should not be treated as a hard failure.
