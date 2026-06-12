# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/block_header_encoder.c

## Purpose
Encodes `.xz` Block Headers, including size fields, filter flags, padding, and the header CRC32.

## Important APIs/Data Structures
- `lzma_block_header_size(lzma_block *block)` computes padded header length.
- `lzma_block_header_encode(const lzma_block *block, uint8_t *out)` serializes the header.

## Control Flow
`lzma_block_header_size` sums the fixed fields, optional compressed/uncompressed sizes, and each filter’s encoded flag size, then rounds to a four-byte boundary. `lzma_block_header_encode` validates the block, writes header size and flags, emits optional VLI fields and filter flags, zero-fills padding, and appends a CRC32 over the header payload.

## Dependencies
Depends on `common.h` for VLI and filter helpers and on `check.h` for CRC32 generation.

## Integration Points
Used by both streaming and one-shot Block encoders before payload emission, and by fallback uncompressed-Block wrapping in `block_buffer_encoder.c`.

## Risks
Header-size computation intentionally does not fully validate final Block-size limits because callers may reserve with exaggerated compressed sizes first; that makes correct caller sequencing important.

## Test/Build Signals
The encoder is tightly tied to format constants like `LZMA_BLOCK_HEADER_SIZE_MAX` and to `lzma_filter_flags_*` helpers, which are the main correctness signals for builds touching Block layout.
