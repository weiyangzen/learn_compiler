# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/filter_buffer_encoder.c

## Purpose
Implements single-call raw encoding for an already-specified filter chain, mirroring the streaming raw encoder with simpler buffer semantics.

## Important APIs/Data Structures
- `lzma_raw_buffer_encode()`: validates buffers, initializes a temporary raw encoder, encodes the whole input with `LZMA_FINISH`, and converts streaming-style status codes into one-shot results.
- `lzma_next_coder`: temporary holder for the encoder chain.

## Control Flow
After basic argument checks, the function initializes the raw encoder, remembers the original output position, and encodes from a local `in_pos = 0`. `LZMA_STREAM_END` becomes `LZMA_OK`. If the underlying coder returns `LZMA_OK`, the only expected interpretation in this one-shot wrapper is output exhaustion, so the wrapper converts it to `LZMA_BUF_ERROR` and restores the caller’s output position before returning.

## Dependencies
Depends on `filter_encoder.h`, which supplies the raw encoder initialization entry point and internal coder abstractions.

## Integration Points
This wrapper is the non-streaming front end for the encoder registry in `filter_encoder.c` and chain assembly in `filter_common.c`. It is the raw-filter equivalent of liblzma’s other buffer-to-buffer convenience APIs.

## Risks
The wrapper preserves only the original output position on failure, not any partial compressed data semantics; callers must treat the output buffer as invalid on error. It also assumes that “`LZMA_OK` after `LZMA_FINISH`” means insufficient output space, which matches current raw encoders but is still a behavioral contract across the coder stack.

## Test/Build Signals
Assertions document the expectation that a non-terminating successful run can only happen when the output buffer is full. Link-time integration depends on `lzma_raw_encoder_init()` and generic coder cleanup.
