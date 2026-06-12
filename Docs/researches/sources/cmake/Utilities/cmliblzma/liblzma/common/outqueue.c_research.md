# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/outqueue.c

## Purpose
Implements the output-buffer queue used by multithreaded coders to hand completed or partially completed buffers from worker threads to the main thread in order.

## Important APIs/Data Structures
- `lzma_outq` and `lzma_outbuf` are defined in the companion header.
- Public helpers: `lzma_outq_memusage`, `lzma_outq_init`, `lzma_outq_end`, `lzma_outq_clear_cache`, `lzma_outq_clear_cache2`, `lzma_outq_prealloc_buf`, `lzma_outq_get_buf`, `lzma_outq_is_readable`, `lzma_outq_read`, `lzma_outq_enable_partial_output`.
- Internal helpers: `move_head_to_cache()` and `free_one_cached_buffer()`.

## Control Flow
The queue keeps in-use buffers in FIFO order and an optional same-sized cache list for reuse. Initialization moves any still-linked active buffers back to cache, shrinks cache if the thread-derived buffer limit decreased, and resets read position. Producers preallocate a correctly sized cache buffer, claim it with `lzma_outq_get_buf()`, and later mark it finished or partially updated. Consumers call `lzma_outq_read()` to copy readable bytes from the head buffer, and once a finished buffer is fully drained it is moved back to cache and its completion status is returned.

## Dependencies
Depends only on `outqueue.h` and the generic allocator/buffer helpers from liblzma common code.

## Integration Points
This is the buffering backbone for `stream_decoder_mt.c` and likely the multithreaded encoder counterpart elsewhere in the project. The partial-output callback hook allows the queue to ask the oldest worker to start publishing progress.

## Risks
Correctness assumes callers serialize reads and state inspection with the same mutex that protects `finished`, `pos`, and related fields. Cache handling intentionally assumes all cached buffers are the same size; switching sizes clears the cache to avoid mixed-size reuse.

## Test/Build Signals
Assertions enforce queue shape invariants and buffer-limit assumptions. The comments explicitly call out that copying from a buffer while holding the caller’s mutex may be a performance concern in threaded decoding.
