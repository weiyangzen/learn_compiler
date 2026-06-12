# Research: sources/cmake/Utilities/cmliblzma/liblzma/lzma/lzma2_encoder.c

## Purpose
Implements the LZMA2 encoder, splitting output into LZMA or uncompressed chunks, generating chunk headers, handling state/property resets, and exposing memory/property helpers.

## Important APIs/Data Structures
- `lzma_lzma2_coder`: owns chunk sequencing, nested LZMA encoder handle, current options, reset flags, chunk sizes, and a staging buffer for headers plus compressed payload.
- `lzma_lzma2_encoder_init()`: exported raw-filter initializer.
- `lzma_lzma2_encoder_memusage()`: size estimator.
- `lzma_lzma2_props_encode()`: encodes the external one-byte LZMA2 properties field.
- `lzma_lzma2_block_size()`: suggests a multithreaded Block size derived from dictionary size.
- Internal helpers `lzma2_header_lzma()`, `lzma2_header_uncompressed()`, and `lzma2_encoder_options_update()`.

## Control Flow
`lzma2_encode()` is a state machine. It starts a chunk, asks the nested LZMA encoder to compress into a staging buffer until the chunk ends, compares compressed and uncompressed sizes, and either emits an LZMA chunk or falls back to an uncompressed chunk. Separate states then copy either the staged compressed chunk or the raw dictionary bytes to the caller’s output. Option updates are allowed only at chunk boundaries and only for `lc/lp/pb`, forcing later property/state reset headers.

## Dependencies
Depends on `lz_encoder.h`, `lzma_encoder.h`, `fastpos.h`, and `lzma2_encoder.h`. It uses the generic LZ encoder shell and a nested LZMA encoder implementation.

## Integration Points
This is the concrete encoder backend passed into `lzma_lz_encoder_init()`. Its `lzma_lz_options` adjustments influence how much history the generic LZ shell preserves so uncompressed chunk fallback remains possible.

## Risks
The compression-vs-uncompressed fallback path is the main behavioral risk because it depends on `mf->read_ahead`, preserved history, and exact chunk-size accounting. Mid-stream option updates are intentionally restricted. Property encoding also depends on the same distance-slot logic used elsewhere, so any `fastpos` regression leaks into LZMA2 metadata.

## Test/Build Signals
Important signals include chunk-boundary tests, uncompressed fallback cases, option-update behavior after flushes, property round trips, and block-size calculations for extreme dictionary sizes.
