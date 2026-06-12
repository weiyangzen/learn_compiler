# Research: sources/cmake/Utilities/cmzstd/lib/common/pool.c

## Purpose
`pool.c` implements the internal thread-pool used by multithreaded zstd code in `cmzstd`. It manages worker threads, a bounded circular job queue, resizing, shutdown, and a single-threaded fallback when `ZSTD_MULTITHREAD` is not enabled.

## Important APIs/data structures
- Public constructors and lifecycle functions: `ZSTD_createThreadPool()`, `POOL_create()`, `POOL_create_advanced()`, `POOL_free()`, `POOL_joinJobs()`, `ZSTD_freeThreadPool()`, `POOL_resize()`, and `POOL_sizeof()`.
- Job submission APIs: `POOL_add()` and `POOL_tryAdd()`.
- Internal worker entry point: `POOL_thread()`.
- Core structures:
  - `POOL_job`, which pairs a `POOL_function` with its opaque argument.
  - `POOL_ctx`, which stores custom allocators, thread handles, circular queue indices/storage, busy-thread count, empty/shutdown flags, and the queue mutex/condition variables.
- Fallback no-thread structure: a minimal `POOL_ctx_s` with a dummy field plus the singleton `g_poolCtx`.

## Control flow
- In multithreaded builds, `POOL_create_advanced()` validates parameters, allocates the context, allocates a queue with one extra slot to distinguish full from empty, initializes mutex/condition variables, allocates thread handles, then spawns `numThreads` workers.
- `POOL_thread()` loops forever, waiting under `queueMutex` until the queue is non-empty and the active busy-thread count is below `threadLimit`. It exits only after `shutdown` is set.
- When a worker pops a job, it advances `queueHead`, increments `numThreadsBusy`, updates `queueEmpty`, signals pushers that space exists, runs the callback outside the lock, then decrements `numThreadsBusy` and signals again after completion.
- `POOL_add()` blocks while `isQueueFull()` reports no capacity, then enqueues the job through `POOL_add_internal()`. `POOL_tryAdd()` performs the same enqueue path but returns immediately if full.
- `POOL_joinJobs()` waits until both the queue is empty and `numThreadsBusy == 0`.
- `POOL_resize()` locks the queue, calls `POOL_resize_internal()`, broadcasts to wake sleeping workers, and unlocks.
- `POOL_resize_internal()` either lowers `threadLimit` in place or reallocates a larger thread-handle array and spawns additional workers.
- `POOL_free()` triggers `POOL_join()` which sets `shutdown`, broadcasts both condition variables, joins all created threads, and then destroys synchronization primitives and frees memory.
- In non-multithreaded builds, creation returns the singleton context and `POOL_add()`/`POOL_tryAdd()` execute jobs synchronously.

## Dependencies
- `../common/allocations.h` provides `ZSTD_customCalloc()` and `ZSTD_customFree()`.
- `zstd_deps.h` supplies base types and `ZSTD_memcpy()`.
- `debug.h` provides `assert()`.
- `pool.h` provides public declarations and the `POOL_function` type.
- Under `ZSTD_MULTITHREAD`, `threading.h` provides the pthread/Windows abstraction layer used for mutexes, condition variables, and threads.

## Integration points
- The zstd multithreaded front-end uses this file through the `POOL_*` APIs and the compatibility wrappers `ZSTD_createThreadPool()` / `ZSTD_freeThreadPool()`.
- `POOL_create_advanced()` threads custom allocators from `ZSTD_customMem` through every allocation, allowing integration with zstd’s configurable memory model.
- The `threadLimit` vs `threadCapacity` split allows dynamic throttling without destroying and recreating the pool.

## Risks
- Queue correctness depends on the circular-buffer invariants and the special handling when `queueSize == 1`; regressions there would surface as deadlocks or dropped work.
- Shrinking the pool only lowers `threadLimit`; excess worker threads exit later when they wake and observe `shutdown`, so reasoning about live thread count requires care.
- `POOL_add_internal()` silently drops work if `shutdown` is already set, which is safe during teardown but can hide late submitter bugs.
- Job callbacks execute with no internal panic/exception handling, so any callback misuse can destabilize the process.
- The non-multithreaded fallback changes semantics from asynchronous to synchronous execution, which can mask race-sensitive bugs in tests.

## Test/build signals
- The file is explicitly split by `#ifdef ZSTD_MULTITHREAD`, so both build modes matter.
- Assertions guard non-null contexts and singleton usage in the fallback path.
- Observable behavior worth testing includes queue backpressure, `POOL_tryAdd()` rejection, resize growth, join waiting, and synchronous fallback execution when threading is disabled.
