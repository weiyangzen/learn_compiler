# Research: sources/cmake/Utilities/cmliblzma/liblzma/lzma/lzma2_encoder.h

## Purpose
Declares the public/internal entry points and format constants for the LZMA2 encoder.

## Important APIs/Data Structures
- Constants `LZMA2_CHUNK_MAX`, `LZMA2_UNCOMPRESSED_MAX`, `LZMA2_HEADER_MAX`, and `LZMA2_HEADER_UNCOMPRESSED`.
- `lzma_lzma2_encoder_init()`: encoder initializer declaration.
- `lzma_lzma2_encoder_memusage()`: memusage declaration.
- `lzma_lzma2_props_encode()`: one-byte property encoder declaration.
- `lzma_lzma2_block_size()`: helper declaration for suggested Block sizing.

## Control Flow
The header contains no runtime control flow; it defines the numeric chunking constraints that shape the encoder state machine in `lzma2_encoder.c`.

## Dependencies
Includes `common.h` for liblzma base types and declarations.

## Integration Points
Shared by the encoder implementation and any higher-level code that needs LZMA2 format limits or helper APIs, including multithreaded Block sizing logic.

## Risks
Changing these constants would alter on-stream chunking behavior and must stay aligned with the LZMA2 format specification.

## Test/Build Signals
Build-time consistency between this header and `lzma2_encoder.c` is essential. Runtime tests should indirectly validate the constants through chunk-size edge cases.
