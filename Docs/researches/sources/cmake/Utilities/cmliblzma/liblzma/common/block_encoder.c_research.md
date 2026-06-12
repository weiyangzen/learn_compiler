# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/block_encoder.c

## Purpose
Implements streaming encode of a single `.xz` Block, including payload compression, Block Padding, and integrity-check emission.

## Important APIs/Data Structures
- `lzma_block_coder` stores the nested raw encoder, size counters, check state, and sequence.
- `lzma_block_encoder_init(...)` initializes the nested raw filter chain.
- `lzma_block_encoder(...)` is the public stream setup API.
- `block_encoder_update(...)` allows filter updates mid-stream for supported workflows.

## Control Flow
In `SEQ_CODE`, the wrapper forwards input to the raw encoder, accumulates compressed and uncompressed sizes, and updates the integrity check on consumed input. Once the nested encoder signals end at `LZMA_FINISH`, it writes the final sizes back to `lzma_block`, emits zero padding to a four-byte boundary in `SEQ_PADDING`, finalizes the check, and copies the check bytes out in `SEQ_CHECK`.

## Dependencies
Depends on `block_encoder.h`, `filter_encoder.h`, and `check.h`.

## Integration Points
This is the streaming counterpart to `block_buffer_encoder.c` and is used as the Block-level encoder underneath higher stream/container encoders.

## Risks
Accounting must stay synchronized with nested encoder progress or the resulting Index metadata becomes wrong. The update path only works while still in `SEQ_CODE`, so misuse after finishing is correctly rejected as program error.

## Test/Build Signals
The initializer validates block version, check ID support, and enables `RUN`, `SYNC_FLUSH`, and `FINISH`. `COMPRESSED_SIZE_MAX` from the header defines a central build-time constraint.
