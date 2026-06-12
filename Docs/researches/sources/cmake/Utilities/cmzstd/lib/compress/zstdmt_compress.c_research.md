# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstdmt_compress.c

## Purpose

This file implements Zstandard's internal multi-threaded compression engine. It owns job partitioning, worker submission, per-job compression state, shared buffer pools, overlap/prefix handling between jobs, optional long-distance match preprocessing, rsyncable chunk boundaries, and streaming flush coordination. It is the concrete backend behind the `ZSTDMT_*` internal API used by the main compressor when multi-threading is enabled.

## Important APIs/Data Structures

- `ZSTDMT_CCtx` is the central multi-threaded compression context. It stores the worker pool, job table, buffer pools, compression parameters, streaming state, round input buffer, prefix overlap configuration, dictionary state, and frame progress counters.
- `ZSTDMT_jobDescription` is the per-job record shared between the main thread and a worker. Important fields are `src`, `prefix`, `dstBuff`, `consumed`, `cSize`, `params`, `cdict`, `firstJob`, `lastJob`, and the per-job mutex/condition variable.
- `ZSTDMT_bufferPool` and the `Buffer` wrapper provide thread-safe reusable output buffers sized from `ZSTD_compressBound(targetSectionSize)`.
- `ZSTDMT_seqPool` is a specialized wrapper around the generic buffer pool for `RawSeqStore_t` storage used by long-distance matching.
- `ZSTDMT_CCtxPool` caches `ZSTD_CCtx` worker contexts so workers can reuse compressor state instead of reallocating on every job.
- `SerialState` serializes pieces that must remain globally ordered across jobs: checksum accumulation, long-distance match state, dictionary-window tracking, and the monotonically increasing `nextJobID`.
- Public or externally consumed entry points in this file are `ZSTDMT_createCCtx_advanced()`, `ZSTDMT_freeCCtx()`, `ZSTDMT_sizeof_CCtx()`, `ZSTDMT_initCStream_internal()`, `ZSTDMT_compressStream_generic()`, `ZSTDMT_nextInputSizeHint()`, `ZSTDMT_toFlushNow()`, `ZSTDMT_updateCParams_whileCompressing()`, and `ZSTDMT_getFrameProgression()`.

## Control Flow

- Initialization starts in `ZSTDMT_createCCtx_advanced_internal()`, which allocates the thread pool, jobs table, buffer pool, sequence pool, CCtx pool, and serial state. The public wrapper returns `NULL` when `ZSTD_MULTITHREAD` is not compiled in.
- Frame setup happens in `ZSTDMT_initCStream_internal()`. It resizes worker-related resources if `nbWorkers` changed, normalizes `jobSize`, resets old unfinished state, configures dictionary handling, computes overlap and section size, sizes the output buffer pool, allocates the round input buffer, and resets `SerialState`.
- Streaming input enters through `ZSTDMT_compressStream_generic()`. The function tries to obtain a safe slice of the round buffer with `ZSTDMT_tryGetInputRange()`, copies user input into `inBuff`, optionally cuts at rsync synchronization points with `findSynchronizationPoint()`, and decides when a buffered section becomes a compression job.
- `ZSTDMT_createCompressionJob()` copies the current buffered section into the next circular job slot, records prefix overlap and dictionary usage, updates rolling prefix state for the next job, and either posts the worker with `POOL_tryAdd()` or marks the job as `jobReady` if no worker is immediately available.
- Worker execution runs in `ZSTDMT_compressionJob()`. The worker obtains a `ZSTD_CCtx`, output buffer, and optional raw-sequence buffer; performs serial preprocessing with `ZSTDMT_serialState_genSequences()`; initializes compression using either a dictionary or raw prefix; applies external sequences; compresses the job in `4 * ZSTD_BLOCKSIZE_MAX` chunks; and continuously updates `job->cSize` and `job->consumed` so the main thread can flush partial output.
- Ordered global work is enforced by `SerialState`. `ZSTDMT_serialState_genSequences()` blocks until `nextJobID` reaches the job's ID, then updates long-distance matching state and checksum in submission order. `ZSTDMT_serialState_ensureFinished()` advances the serial queue on failure so later jobs do not deadlock behind an errored one.
- Flushing happens in `ZSTDMT_flushProduced()`. The main thread watches the oldest unflushed job, optionally blocks on its condition variable, copies produced bytes into the caller's `ZSTD_outBuffer`, appends the frame checksum to the final multi-job frame when needed, and releases the job buffer once the job is both fully compressed and fully flushed.
- Buffer reuse in the round input window is guarded by `ZSTDMT_getInputDataInUse()`, `ZSTDMT_isOverlapped()`, `ZSTDMT_doesOverlapWindow()`, and `ZSTDMT_waitForLdmComplete()`. They prevent the main thread from overwriting input still referenced by active jobs or by the long-distance matcher window.

## Dependencies

- Common infrastructure comes from `allocations.h`, `zstd_deps.h`, `mem.h`, `pool.h`, and `threading.h` for allocators, memory helpers, thread pools, mutexes, and condition variables.
- Compression internals come from `zstd_compress_internal.h`, including parameter helpers, block/frame helpers, prefix/window management, error helpers, and tracing.
- Long-distance match support comes from `zstd_ldm.h`, especially `ZSTD_ldm_adjustParameters()`, `ZSTD_ldm_getMaxNbSeq()`, `ZSTD_ldm_fillHashTable()`, and `ZSTD_ldm_generateSequences()`.
- Dictionary and worker context behavior depends on broader zstd internals such as `ZSTD_createCCtx_advanced()`, `ZSTD_createCDict_advanced()`, `ZSTD_compressBegin_advanced_internal()`, `ZSTD_compressContinue_public()`, `ZSTD_compressEnd_public()`, and `ZSTD_writeLastEmptyBlock()`.
- Checksum accumulation uses `XXH64_state_t`, `XXH64_reset()`, `XXH64_update()`, and `XXH64_digest()`.

## Integration Points

- The header `zstdmt_compress.h` exposes this file's internal API to `zstd_compress.c`, which chooses between single-threaded and multi-threaded paths.
- The worker pool abstraction means this file can either own its own `POOL_ctx` or attach to a caller-provided `ZSTD_threadPool`.
- Raw dictionary content and prepared `ZSTD_CDict` objects are both supported, with only the first job using the prepared dictionary and later jobs using overlap/prefix state.
- Long-distance matching is split across threads: serial sequence generation occurs here, while actual sequence consumption is injected into each worker `ZSTD_CCtx` via `ZSTD_referenceExternalSequences()`.
- Frame progression and flush readiness are surfaced upward through `ZSTDMT_getFrameProgression()` and `ZSTDMT_toFlushNow()`, enabling the outer streaming API to report progress and make backpressure decisions.

## Risks

- Concurrency correctness is subtle. Shared fields like `cSize`, `consumed`, `dstFlushed`, `nextJobID`, and serial-state windows rely on disciplined locking and ordering assumptions; regressions here can cause deadlocks, data races, or out-of-order frame assembly.
- Prefix overlap handling is correctness-sensitive. Reusing round-buffer memory before active jobs or the LDM window are finished would corrupt references used by non-first jobs.
- Error propagation must unblock serial sequencing. The explicit skip logic in `ZSTDMT_serialState_ensureFinished()` exists because a failed job would otherwise stall later jobs forever.
- The implementation relies on invariants around frame headers and repcode invalidation for non-first jobs. The explicit `assert(!ZSTD_window_hasExtDict(...))` shows that external-dictionary interactions are a fragile area.
- Rsyncable mode changes flush boundaries based on rolling hashes. Off-by-one mistakes in `findSynchronizationPoint()` would alter chunking behavior and could affect determinism or compatibility expectations.
- Pool expansion helpers free and recreate pools instead of preserving cached entries. That keeps logic simple but can drop warm state and increases sensitivity to reconfiguration during initialization.

## Test/Build Signals

- Multi-threaded functionality is compile-gated by `#ifdef ZSTD_MULTITHREAD`; without it, creation fails and callers must fall back to single-threaded compression.
- The file is instrumented with many `assert()` calls, `DEBUGLOG()` traces, and mutex-wait diagnostics, indicating that debug builds are expected to catch ordering and capacity regressions.
- Build behavior depends on thread, pool, and allocator support from the local zstd vendored sources rather than external libraries beyond pthread-like primitives abstracted in `threading.h`.
- No standalone tests live in this file, but the strongest source-level validation signals are the explicit corruption-prevention assertions around buffer overlap, completed-job flushing, job-table sizing, and dictionary/prefix invariants.
- `ZSTDMT_sizeof_CCtx()` and the pool sizing helpers suggest memory-footprint tests or diagnostics are important integration signals when changing worker counts or job sizing policy.
