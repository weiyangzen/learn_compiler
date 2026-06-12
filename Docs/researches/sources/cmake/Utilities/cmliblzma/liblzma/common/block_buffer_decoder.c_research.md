# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/block_buffer_decoder.c

## Purpose
Implements a single-call decoder for one `.xz` Block into a caller-provided output buffer.

## Important APIs/Data Structures
- `lzma_block_buffer_decode(...)` is the exported API.
- Uses a stack-local `lzma_next_coder block_decoder = LZMA_NEXT_CODER_INIT`.

## Control Flow
The function validates positions and nullability, initializes a block decoder, remembers the original input and output positions, runs the nested decoder once with `LZMA_FINISH`, translates `LZMA_STREAM_END` to `LZMA_OK`, and restores positions on failure. If decoding stalls with `LZMA_OK`, it distinguishes truncated input from insufficient output space based on which buffer was exhausted.

## Dependencies
Depends on `block_decoder.h` and the common next-coder lifecycle helpers.

## Integration Points
Provides a convenience wrapper over the streaming Block decoder for callers that already have the entire Block buffered.

## Risks
The truncated-input heuristic assumes processing the last byte of a Block never yields output, which the code notes could break if future filters change end-marker behavior.

## Test/Build Signals
No special build switches appear here. The function’s cleanup comment highlights an internal contract: failed initializer paths are not required to self-clean, so callers must always run `lzma_next_end`.
