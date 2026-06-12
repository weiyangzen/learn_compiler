# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/stream_buffer_decoder.c

## Purpose
Offers a single-call `.xz` Stream decoder that wraps the streaming stream decoder and normalizes its behavior for full-buffer input/output use.

## Important APIs/Data Structures
- `lzma_stream_buffer_decode()`: one-shot interface with explicit `memlimit`, flags, allocator, and caller-managed positions.
- Temporary `lzma_next_coder stream_decoder`.

## Control Flow
The wrapper validates arguments, rejects `LZMA_TELL_ANY_CHECK` because one-shot mode cannot surface that intermediate status cleanly, initializes the normal stream decoder, snapshots caller positions, and decodes with `LZMA_FINISH`. `LZMA_STREAM_END` becomes `LZMA_OK`. On failure it restores the original positions; if the inner decoder merely returned `LZMA_OK`, the wrapper distinguishes truncated input from insufficient output space based on whether all input was consumed. On `LZMA_MEMLIMIT_ERROR` it queries `memconfig` to return the required memory through `*memlimit`.

## Dependencies
Depends on `stream_decoder.h` and the single-threaded stream decoder implementation behind it.

## Integration Points
This is the buffer-to-buffer convenience façade for `.xz` Stream decompression and is the analogue of the raw and Index one-shot helpers.

## Risks
Like the other one-shot wrappers, this API intentionally discards partial progress on error by restoring positions. It also encodes one-shot-specific policy, such as banning `LZMA_TELL_ANY_CHECK`, which differs from the streaming API.

## Test/Build Signals
The comments note a missing optimization: reusing the caller’s output buffer as workspace. Memory-limit propagation through `memconfig` is an important observable behavior.
