# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/stream_decoder_mt.c

## Purpose
Implements the multithreaded `.xz` Stream decoder, balancing parallel Block decompression against memory limits, ordered output delivery, and compatibility with the single-threaded API surface.

## Important APIs/Data Structures
- `worker_state` and `partial_update_mode`: worker-thread lifecycle and partial-progress publication states.
- `worker_thread`: per-thread input/output buffers, nested Block decoder, memory accounting, progress counters, and synchronization primitives.
- `struct lzma_stream_coder`: global decode state machine, shared Block/Header state, output queue, memory-limit thresholds, progress tracking, worker pool, and error propagation fields.
- Key functions: `worker_decoder()`, `read_output_and_wait()`, `decode_block_header()`, `stream_decode_mt()`, `stream_decoder_mt_memconfig()`, `stream_decoder_mt_get_progress()`, `stream_decoder_mt_init()`.

## Control Flow
The main state machine mirrors the single-threaded decoder at the stream level, but after Block Header parsing it decides between threaded mode and direct single-threaded mode based on known block sizes, integer-safety checks, and two memory limits: `memlimit_threading` for preferred parallel operation and `memlimit_stop` for the absolute ceiling. In threaded mode it waits until enough memory, an output-queue slot, and a worker thread are available; then it assigns the block to a worker and concurrently drains ordered output through `outqueue`. Workers decode complete blocks, optionally publish partial progress for the oldest queued buffer, and report errors or completion back to the main thread. The decoder preserves single-threaded-style semantics by optionally draining all output before surfacing non-fail-fast errors, while still supporting timeouts and progress reporting.

## Dependencies
Depends on `common.h`, `block_decoder.h`, `stream_decoder.h`, `index.h`, `outqueue.h`, thread primitives from the common layer, and the same hash-based Index validation used by the single-threaded decoder.

## Integration Points
This file is the high-performance counterpart to `stream_decoder.c`, reusing the same stream-format checks but integrating with `lzma_mt` options, output-queue management, and threaded progress/memory accounting.

## Risks
This is the most concurrency-sensitive file in the subset. Correctness depends on careful separation of state protected by worker mutexes versus the global mutex, on consistent memory counters across active/cached workers and queued buffers, and on nuanced waiting rules that avoid both premature `LZMA_BUF_ERROR` and busy-wait loops. Error handling intentionally differs depending on `LZMA_FAIL_FAST`, so behavioral regressions can be subtle.

## Test/Build Signals
The file exposes `memconfig` and `get_progress` hooks, has explicit timeout behavior, and contains many comments documenting compatibility goals with older single-threaded calling patterns. The presence of both threaded and direct-mode paths means coverage needs to exercise mode switches as well as concatenated streams and truncated-input cases.
