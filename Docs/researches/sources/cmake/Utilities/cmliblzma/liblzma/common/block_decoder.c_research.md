# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/block_decoder.c

## Purpose
Implements streaming decode of a single `.xz` Block, including decompression, Block Padding validation, and integrity-check verification.

## Important APIs/Data Structures
- `lzma_block_coder` tracks sequence state, nested raw decoder, size accounting, configured limits, check state, and `ignore_check`.
- `lzma_block_decoder_init(...)` initializes the decoder.
- `lzma_block_decoder(...)` is the public stream setup API.

## Control Flow
`block_decode` begins in `SEQ_CODE`, where it bounds the nested raw decoder’s visible input and output using known or derived compressed/uncompressed limits. After the nested decoder returns `LZMA_STREAM_END`, it validates final sizes, transitions to `SEQ_PADDING` to consume zero padding to a four-byte boundary, and then to `SEQ_CHECK` to read and optionally verify the Check field against the calculated digest.

## Dependencies
Depends on `block_decoder.h`, `filter_decoder.h`, and `check.h`.

## Integration Points
This is the core Block consumer used by stream decoding and by the single-call wrapper in `block_buffer_decoder.c`.

## Risks
The file relies on subtle invariants between header-declared sizes, nested filter behavior, and end-marker semantics. `ignore_check` also changes the validation contract for callers using version-1 `lzma_block`.

## Test/Build Signals
The implementation validates `lzma_block` versioning, `LZMA_VLI` ranges, and supported action modes (`RUN` and `FINISH`). It also documents how unknown sizes are translated into safe upper limits.
