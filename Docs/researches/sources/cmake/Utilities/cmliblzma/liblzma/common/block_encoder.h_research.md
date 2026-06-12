# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/block_encoder.h

## Purpose
Declares the Block encoder initializer and defines the maximum compressed-data size accepted by Block encoding code.

## Important APIs/Data Structures
- `COMPRESSED_SIZE_MAX` bounds the Compressed Data field so a complete Block still fits within valid `LZMA_VLI` limits.
- Declares `lzma_block_encoder_init(...)`.

## Control Flow
There is no runtime control flow in the header. Its main role is to centralize a size-limit constant shared by multiple implementation files.

## Dependencies
Depends on `common.h` for VLI constants and shared types.

## Integration Points
Included by `block_encoder.c` and `block_buffer_encoder.c`, ensuring both streaming and one-shot encoders apply the same maximum-size rule.

## Risks
If `COMPRESSED_SIZE_MAX` drifts from actual Block-format constraints, callers may see either needless rejections or invalid oversized Blocks.

## Test/Build Signals
The comment explains the sizing rationale in detail, signaling that the constant is part of format-safety enforcement rather than a performance choice.
