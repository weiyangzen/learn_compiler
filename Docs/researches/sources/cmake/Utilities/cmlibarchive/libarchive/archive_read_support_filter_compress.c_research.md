# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_filter_compress.c

## Purpose
This file implements a native decoder for classic Unix `compress`/`.Z` streams using in-tree LZW logic rather than an external library.

## Important APIs/data structures
- `struct private_data` stores input bit-buffer state, output block storage, decompression status, and the LZW dictionary arrays (`prefix`, `suffix`, `stack`).
- `compress_bidder_bid()` checks the `0x1F 0x9D` magic and validates reserved bits in the third header byte.
- `compress_bidder_init()` allocates state, skips the header bytes with `getbits()`, extracts stream parameters, initializes dictionary state, and primes the first code read.
- `compress_filter_read()` drains pending bytes from the expansion stack or calls `next_code()` until the output block is filled or EOF is reached.
- `next_code()` implements LZW dictionary expansion, reset-code handling, KwKwK special-case resolution, and code-width growth.
- `getbits()` incrementally refills the local bit buffer from `__archive_read_filter_ahead()` and tracks upstream bytes that still need to be formally consumed.

## Control flow
1. Registration adds the bidder under the label `compress (.Z)`.
2. Bid selection is based on a short fixed signature and header-bit validation.
3. Initialization allocates a `64 KiB` output block and parses the compression parameters immediately.
4. Each read call either returns bytes already expanded onto the stack or pulls the next LZW code and expands it into reverse-order stack storage.
5. Reset codes clear dictionary growth state and account for the historical junk-byte alignment quirk in old `compress` streams.
6. Close simply frees output/state allocations.

## Dependencies
- No external decompression library; the algorithm is implemented entirely in this file.
- Relies on core filter helpers from `archive_read_private.h`.

## Integration points
- The filter is fully native, so `archive_read_support_filter_all()` can enable it without depending on system executables.
- Its bitstream reader uses libarchive's ahead/consume model rather than copying whole inputs up front, matching other filter implementations.

## Risks
- LZW decoding logic is intricate and stateful; malformed code sequences, reset alignment handling, and dictionary growth are all bug-prone areas.
- `debug_buff`/`debug_index` static locals in `next_code()` are harmless but signal legacy debugging residue.
- Since the implementation is native and handwritten, behavioral regressions are more likely to come from algorithm maintenance than build configuration.

## Test/build signals
- Strong tests should cover reset-code streams, maximum dictionary growth, malformed code paths, and EOF handling when `getbits()` runs dry.
- Because there is no optional backend, build variability is low; correctness is the main signal.
- The in-source commentary explicitly notes the implementation was simplified from historic `compress` code, which makes algorithm-focused regression coverage important.
