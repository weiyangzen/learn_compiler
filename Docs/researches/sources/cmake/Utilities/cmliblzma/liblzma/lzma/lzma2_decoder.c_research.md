# Research: sources/cmake/Utilities/cmliblzma/liblzma/lzma/lzma2_decoder.c

## Purpose
Implements the LZMA2 decoder, including chunk-header parsing, dictionary-reset semantics, property changes, embedded LZMA chunk decoding, and uncompressed chunk copying.

## Important APIs/Data Structures
- `lzma_lzma2_coder`: state for the chunk parser, nested LZMA decoder, chunk sizes, reset flags, and current LZMA options.
- `lzma_lzma2_decoder_init()`: exported raw-filter initializer.
- `lzma_lzma2_decoder_memusage()`: size estimator.
- `lzma_lzma2_props_decode()`: decodes the one-byte external LZMA2 properties field.
- Internal `lzma2_decode()`: main chunk state machine.

## Control Flow
`lzma2_decode()` iterates through a sequence enum: read control byte, parse uncompressed/compressed sizes, optionally parse new properties, then either run the nested LZMA decoder or copy uncompressed bytes into the dictionary. Control-byte classes decide whether to reset dictionary state, reset LZMA state, or require new properties. Dictionary resets are surfaced through `dict_reset()` so the outer LZ wrapper can flush/reset at the right time.

## Dependencies
Depends on `lzma2_decoder.h`, `lz_decoder.h`, and `lzma_decoder.h`. It reuses the generic LZ-decoder shell and delegates actual LZMA symbol decoding to a nested `lzma_lz_decoder`.

## Integration Points
This file is the concrete decoder backend passed to `lzma_lz_decoder_init()`. It is also the authority for mapping the container-level one-byte LZMA2 properties field into an `lzma_options_lzma` dictionary size.

## Risks
The control-byte state machine is dense and easy to regress, especially around reset rules and the distinction between compressed-size tracking and LZMA decoder completion. Property handling is strict: compressed chunks without required properties are rejected. Preset-dictionary handling also affects whether the first chunk must request a dictionary reset.

## Test/Build Signals
Strong signals include chunk-by-chunk decode tests covering all control-byte classes, property changes, preset dictionaries, uncompressed chunks, and corruption cases where chunk sizes do not line up with nested LZMA termination.
