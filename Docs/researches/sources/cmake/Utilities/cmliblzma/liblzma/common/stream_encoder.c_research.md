# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/stream_encoder.c

## Purpose
Implements the single-threaded `.xz` Stream encoder. It wraps Block encoding, accumulates per-Block size metadata into an Index, and emits the Stream Header and Stream Footer around the encoded Blocks.

## Important APIs/Data Structures
- `lzma_stream_coder`: owns the stream state machine, current `lzma_block`, filter chain copy, reusable Block/Index coders, `lzma_index`, and a small header/footer buffer.
- `lzma_stream_encoder()`: public entry point that installs this coder into `lzma_stream`.
- `stream_encoder_update()`: updates filters either before a Block starts or via the Block encoder’s filter-update hook while a Block is active.
- `block_encoder_init()`: validates the Block options and initializes `lzma_block_encoder_init()`.

## Control Flow
`stream_encode()` runs a sequence-driven loop: write Stream Header, initialize a Block, emit Block Header, delegate payload coding to the Block encoder, append the finished Block to the Index, encode the Index, then emit the Stream Footer. Flush-style actions are translated for Block encoding with a small action conversion table. Empty-stream and “finish without new data” cases skip directly from Block initialization to Index encoding.

## Dependencies
Depends on `block_encoder.h` and `index_encoder.h` for payload and Index serialization. Uses stream-flag helpers, Block header sizing/encoding, `lzma_index_*`, `lzma_filters_copy/free`, and the `lzma_next_coder` abstraction from shared liblzma infrastructure.

## Integration Points
This is the implementation behind `lzma_stream_encoder()`. It is called through the generic `lzma_code()` path after `lzma_next_strm_init()`, exposes supported actions on `strm->internal`, and relies on downstream filter-specific Block encoders chosen by the caller’s filter chain.

## Risks
Filter updates are only safe in specific phases; attempting updates while Index/Footer encoding is underway is a programmer error. The code assumes earlier validation made Block header encoding infallible and treats failures there as `LZMA_PROG_ERROR`. Empty-input finish semantics are subtle because `LZMA_FULL_FLUSH` and `LZMA_FINISH` can end a Block boundary without new payload bytes.

## Test/Build Signals
The file advertises support for `LZMA_RUN`, `LZMA_SYNC_FLUSH`, `LZMA_FULL_FLUSH`, `LZMA_FULL_BARRIER`, and `LZMA_FINISH`. Assertions protect impossible state transitions and nonzero unpadded Block sizes. Successful builds require the Block and Index encoder units to be linked in.
