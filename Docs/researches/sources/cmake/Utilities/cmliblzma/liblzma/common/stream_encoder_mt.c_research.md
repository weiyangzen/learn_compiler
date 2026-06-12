# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/stream_encoder_mt.c

## Purpose
Provides the multithreaded `.xz` Stream encoder. It splits input into Blocks, compresses Blocks on worker threads, orders completed Block outputs through an output queue, and still emits a single Stream Header, Index, and Footer.

## Important APIs/Data Structures
- `worker_state`: thread lifecycle states such as `THR_IDLE`, `THR_RUN`, `THR_FINISH`, `THR_STOP`, and `THR_EXIT`.
- `worker_thread`: owns one input buffer, one output buffer handle, a per-thread filter copy, Block encoder state, progress counters, and thread synchronization primitives.
- `lzma_stream_coder`: owns global stream sequencing, filter-chain cache, `lzma_index`, output queue, thread pool bookkeeping, timeout handling, and aggregate progress.
- `lzma_stream_encoder_mt()` / `lzma_stream_encoder_mt_memusage()`: public APIs for initialization and memory estimation.

## Control Flow
The main thread runs `stream_encode_mt()` as a state machine: emit Stream Header, feed worker threads with Block-sized input chunks, drain `lzma_outq`, append finished Blocks to the Index, encode the Index, and emit the Stream Footer. Each worker runs `worker_start()`, waits for work, executes `worker_encode()`, and returns itself to the free-thread stack when done. `stream_encode_in()`, `get_thread()`, and `wait_for_work()` coordinate backpressure between input, output, queue capacity, thread availability, and optional timeout behavior.

## Dependencies
Depends on `filter_encoder.h`, `easy_preset.h`, `block_encoder.h`, `block_buffer_encoder.h`, `index_encoder.h`, and `outqueue.h`. It also depends heavily on the platform threading abstraction (`mythread_*`) plus shared filter-copy, Index, Block, and stream-flag helpers.

## Integration Points
This is the backend for `lzma_stream_encoder_mt()`. It consumes `lzma_mt` options, can derive filters from an easy preset, reports progress through `next->get_progress`, and integrates completed Block metadata into the same `lzma_index` format used by the single-threaded encoder.

## Risks
The file has the highest concurrency risk in this subset: thread state transitions, progress aggregation, and queue ownership must stay synchronized. Mid-Block filter changes are intentionally rejected. `LZMA_SYNC_FLUSH` is not supported here, timeout semantics are nontrivial, and incompressible Blocks fall back to uncompressed Block encoding, which changes performance and output-size expectations.

## Test/Build Signals
Builds depend on threading support, output-queue support, and optional Linux symbol-version sections. The public API only marks `LZMA_RUN`, `LZMA_FULL_FLUSH`, `LZMA_FULL_BARRIER`, and `LZMA_FINISH` as supported. Assertions and overflow guards protect block-size math, queue accounting, and worker-thread lifecycle assumptions.
