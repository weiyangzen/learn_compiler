# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/vli_decoder.c

## Purpose
Decodes liblzma variable-length integers (VLIs) from byte streams, supporting both single-call decoding and incremental stream decoding.

## Important APIs/Data Structures
- `lzma_vli_decode()`: the only exported API here; it updates a caller-provided `lzma_vli`, `vli_pos`, and input cursor.

## Control Flow
If `vli_pos == NULL`, the function enters single-call mode, initializes state locally, and requires at least one input byte. If `vli_pos` is supplied, it validates the in-progress state and returns `LZMA_BUF_ERROR` when more input is needed. The loop consumes 7 bits per byte, stops when the continuation bit clears, rejects non-minimal encodings like multi-byte zero, and errors if the encoded length exceeds `LZMA_VLI_BYTES_MAX`.

## Dependencies
Depends only on `common.h` for `lzma_vli`, constant bounds, and error codes.

## Integration Points
Used wherever `.xz` metadata encodes VLIs, especially Block and Index parsing. The dual single-call/streaming API lets both buffer-oriented and incremental decoders share the same logic.

## Risks
The error-code contract is subtle: single-call mode uses `LZMA_DATA_ERROR` for truncated input while streaming mode uses `LZMA_BUF_ERROR`/`LZMA_OK` until completion. Callers that reuse `vli` or `vli_pos` incorrectly will hit `LZMA_PROG_ERROR`.

## Test/Build Signals
The file is small but format-critical. Good tests cover minimal encoding enforcement, maximum-length rejection, incremental decode boundaries, and exact return-code differences between single-call and streaming modes.
