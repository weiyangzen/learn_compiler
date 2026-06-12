# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/stream_buffer_encoder.c

## Purpose
Implements single-call `.xz` Stream encoding and a corresponding upper-bound size estimator.

## Important APIs/Data Structures
- `lzma_stream_buffer_bound()`: computes a conservative maximum encoded size for a single-block stream.
- `lzma_stream_buffer_encode()`: writes Stream Header, optional Block, Index, and Stream Footer into one output buffer.
- Uses `lzma_stream_flags`, `lzma_block`, and a temporary one-record `lzma_index`.

## Control Flow
The bound helper combines `lzma_block_buffer_bound()` with fixed header/footer/Index overhead and checks overflow against both `SIZE_MAX` and `LZMA_VLI_MAX`. The encoder validates inputs and check type, reserves footer space, emits the Stream Header, optionally encodes one Block if input is non-empty, constructs an Index with zero or one record, serializes that Index to obtain `backward_size`, and finally emits the Stream Footer. The caller’s output position is committed only on total success.

## Dependencies
Depends on `common.h`, `index.h`, block buffer encoding APIs, Stream Header/Footer helpers, and Index encoder functionality.

## Integration Points
This is the one-shot `.xz` encoder counterpart to `stream_buffer_decoder.c`, composing multiple lower-level coders into a complete file-format emission path.

## Risks
The API builds at most a single Block, so it is not a streaming substitute for large or segmented outputs. It also relies on the Index and Block encoders to enforce the more detailed format-size constraints instead of duplicating all checks locally.

## Test/Build Signals
The code treats unsupported integrity checks distinctly via `LZMA_UNSUPPORTED_CHECK`. The separation between bound calculation and actual encode path provides a natural consistency target for tests.
