# Research: sources/cmake/Utilities/cmliblzma/liblzma/simple/simple_coder.c

## Purpose
Implements the shared streaming wrapper for all “simple” BCJ-style filters. It handles chaining to the next coder, buffering incomplete instructions, calling the architecture-specific transform, and exposing a standard `lzma_next_coder` node.

## Important APIs/data structures
- Main private state: `lzma_simple_coder` from `simple_private.h`.
- Key functions:
  - `copy_or_code(...)`
  - `call_filter(...)`
  - `simple_code(...)`
  - `simple_coder_end(...)`
  - `simple_coder_update(...)`
  - `lzma_simple_coder_init(...)`

## Control flow
`simple_code()` first rejects `LZMA_SYNC_FLUSH`, then flushes any already-filtered buffered bytes. If output space is plentiful, it copies buffered unfiltered bytes to `out`, asks the next coder (or raw input) for more data through `copy_or_code()`, filters the produced bytes in place, and moves any trailing unfiltered bytes back into the internal buffer. If data remains buffered, it fills the internal buffer further, runs the architecture-specific `filter()` callback, and flushes as much filtered data as possible.

`copy_or_code()` either byte-copies from input directly or invokes the next coder in the chain, marking `end_was_reached` when the underlying stream finishes. `lzma_simple_coder_init()` allocates the flexible-buffer wrapper, optional filter-specific state, validates `start_offset` alignment against the architecture’s requirement, resets counters, and initializes the next filter in the chain.

## Dependencies
- Includes `simple_private.h`.
- Uses liblzma core helpers like `lzma_bufcpy`, `lzma_alloc`, `lzma_free`, `lzma_next_filter_init`, `lzma_next_filter_update`, and `lzma_next_end`.

## Integration points
- Shared by every architecture-specific file in `liblzma/simple`.
- Bridges raw simple transforms to the standard liblzma filter-chain interface via `lzma_next_coder`.
- Honors optional BCJ properties through `lzma_options_bcj.start_offset`.

## Risks
- Buffering logic is delicate because simple filters may leave a tail of bytes unconverted until more input arrives. Off-by-one mistakes would break reversibility at chunk boundaries.
- `LZMA_SYNC_FLUSH` is explicitly unsupported, so callers expecting generic flush semantics will get `LZMA_OPTIONS_ERROR`.
- The wrapper assumes simple filters preserve byte count exactly; using it with size-changing transforms would be invalid.

## Test/build signals
- Build signal: one shared implementation is reused for all simple filters, reducing duplicated chain-management code.
- Runtime signals: returns `LZMA_OK`, `LZMA_STREAM_END`, `LZMA_OPTIONS_ERROR`, or propagated downstream coder errors.
- Assertions document invariants around end-of-stream handling, buffer positions, and unfiltered tail sizing.
