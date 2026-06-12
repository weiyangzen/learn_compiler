# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/index_encoder.c

## Purpose
Encodes an in-memory `lzma_index` into the `.xz` Index field, both as a streaming coder and as a one-shot buffer helper.

## Important APIs/Data Structures
- `lzma_index_coder`: sequence state, source index pointer, iterator, VLI encode position, and rolling CRC32.
- `lzma_index_encoder_init()`, `lzma_index_encoder()`, `lzma_index_buffer_encode()`.
- Uses `lzma_index_iter` to enumerate records in block order.

## Control Flow
`index_encode()` emits the Index Indicator, record-count VLI, each record’s unpadded and uncompressed sizes, padding bytes, and finally the CRC32. CRC accounting is batched per call using `out_start` to avoid repeated hashing. The streaming initializer allocates or reuses a small coder object; the one-shot buffer API stack-allocates that same state, first checking that the output buffer can hold `lzma_index_size(i)`.

## Dependencies
Depends on `index_encoder.h`, `index.h`, `check.h`, VLI encode helpers, and the iterator/data model from `index.c`.

## Integration Points
This file is consumed by stream-buffer encoding and any caller that needs to serialize an `lzma_index` into a footer-compatible Index field.

## Risks
The implementation assumes the iterator view remains stable during encoding; mutating the source index concurrently would be invalid. The one-shot buffer API treats any non-`STREAM_END` result as unreachable programmer error after preflight size checks, so unexpected lower-level behavior would surface harshly.

## Test/Build Signals
Assertions and unreachable-code comments show that the one-shot path is expected to be deterministic after size prevalidation. CRC batching mirrors the decoder and hash-validator structure, which is a good cross-check signal.
