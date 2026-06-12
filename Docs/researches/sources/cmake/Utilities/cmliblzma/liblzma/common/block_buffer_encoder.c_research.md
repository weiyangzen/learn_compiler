# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/block_buffer_encoder.c

## Purpose
Implements single-call `.xz` Block encoding, including size-bound estimation and a fallback path that wraps incompressible data in uncompressed LZMA2 chunks.

## Important APIs/Data Structures
- `lzma_block_buffer_bound64` and `lzma_block_buffer_bound` estimate worst-case output size.
- `lzma_block_buffer_encode(...)` encodes a normal Block.
- `lzma_block_uncomp_encode(...)` forces uncompressed LZMA2 wrapping.
- Internal helpers `lzma2_bound`, `block_encode_normal`, and `block_encode_uncompressed` drive the two encoding strategies.

## Control Flow
The wrapper validates `lzma_block`, reserves space for Block Check bytes, sets `uncompressed_size`, computes a worst-case `compressed_size`, then tries normal raw-filter compression. If compression fails only because the output buffer filled, it falls back to an uncompressed LZMA2 representation. It then adds Block Padding, computes the configured integrity check, stores `raw_check`, and appends the check bytes.

## Dependencies
Depends on `block_buffer_encoder.h`, `block_encoder.h`, `filter_encoder.h`, `lzma2_encoder.h`, and `check.h`.

## Integration Points
Used by callers that want one-shot Block encoding or size estimation. Its fallback path ensures valid Block output even when user-provided filters do not compress well.

## Risks
The output-size heuristics must align with Block-header and LZMA2 chunk semantics. The fallback-to-uncompressed behavior is useful but means callers may get much larger output than their chosen filter chain would suggest.

## Test/Build Signals
Includes Linux symbol-version compatibility aliases for `lzma_block_uncomp_encode`. Constants such as `HEADERS_BOUND`, `LZMA2_CHUNK_MAX`, and `COMPRESSED_SIZE_MAX` are the key correctness signals.
