# Research: sources/cmake/Utilities/cmliblzma/liblzma/api/lzma/block.h

## Purpose
This header defines the `.xz` Block abstraction and the APIs for encoding, decoding, sizing, and buffer-based manipulation of individual Blocks and Block Headers.

## Important APIs/data structures
The core struct is `lzma_block`, which carries versioning, header size, `lzma_check`, compressed and uncompressed sizes, a filter array, and the raw finalized check bytes. Main APIs include `lzma_block_header_size`, `lzma_block_header_encode`, `lzma_block_header_decode`, `lzma_block_compressed_size`, `lzma_block_unpadded_size`, `lzma_block_total_size`, `lzma_block_encoder`, `lzma_block_decoder`, `lzma_block_buffer_bound`, `lzma_block_buffer_encode`, `lzma_block_uncomp_encode`, and `lzma_block_buffer_decode`.

## Control flow
The documented flow differs by use case. In streamed mode, callers initialize `lzma_block`, then use `lzma_block_encoder` or `lzma_block_decoder` with `lzma_code`. In buffer mode, the single-call helpers perform full encode/decode. Header handling is explicit: callers may reserve header space, encode data to discover final sizes, and then finalize the header using updated `compressed_size` and `header_size`.

## Dependencies
This file depends on `lzma_check` from `check.h`, `lzma_filter` chains from `filter.h`, `lzma_vli` from `vli.h`, and stream mechanics from `base.h`.

## Integration points
`index.h` uses Block sizes as record inputs, and `container.h` stream encoders/decoders operate on sequences of Blocks. Check size and raw check storage connect directly to the public and internal checksum APIs.

## Risks
The strongest documented risk is buffer sizing around the filter array: `filters` must have `LZMA_FILTERS_MAX + 1` entries or header decode can overflow. Version mismatches, unknown sizes, and incorrect check metadata can also cause `LZMA_OPTIONS_ERROR` or validation failures.

## Test/build signals
Useful signals are Block header round-trips, size computations, streamed versus buffer-path consistency, and validation of `raw_check` endianness for CRC outputs. Versioned-structure behavior is another API-compatibility checkpoint.
