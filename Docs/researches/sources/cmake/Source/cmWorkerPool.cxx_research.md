# Research: sources/cmake/Source/cmWorkerPool.cxx

## Purpose
Implements a worker pool that processes queued jobs on multiple threads and can launch read-only child processes with libuv-managed asynchronous I/O.

## Important APIs/Data Structures
- `cmWorkerPoolInternal` owns the queue, worker threads, synchronization primitives, and the shared libuv loop.
- `cmWorkerPoolWorker` represents one worker thread and brokers child-process execution back into the libuv loop via `uv_async_t`.
- `cmUVReadOnlyProcess` encapsulates one spawned process, its stdout/stderr pipes, and result collection.
- `cmUVPipeBuffer` manages libuv pipe reading and callback dispatch.

## Control Flow
`cmWorkerPool::Process` initializes user data and enters `cmWorkerPoolInternal::Process`, which creates async handles, starts worker threads from the libuv loop, and runs `uv_run`. Each worker thread waits on a condition variable, pulls jobs from the queue, respects fence-job semantics, runs the job outside the pool lock, and notifies fence waiters when active work drains.

Process execution inside a job is split across threads: the worker thread requests process startup through an async handle, the libuv loop thread performs `uv_spawn` and stream setup, and callbacks accumulate stdout/stderr and exit status until `UVTryFinish` signals completion. `Abort` clears queued work and wakes workers so the pool can shut down cleanly.

## Dependencies
- `cm3p/uv.h` and `cmUVHandlePtr.h` for libuv handles and process/event-loop integration.
- Standard threading primitives for queue coordination and fence behavior.
- `cmSystemTools::MaybePrependCmdExe` for platform-correct command launching.
- `cmRange` and `cmStringAlgorithms` for data handling and error messages.

## Integration Points
Jobs derive from `cmWorkerPool::JobT`, so higher-level subsystems can schedule arbitrary concurrent work and optionally invoke external commands through `JobT::RunProcess`. Fence jobs provide an ordering primitive for build-like pipelines that need barriers.

## Risks
This code mixes threads, condition variables, and event-loop callbacks, so lifecycle mistakes would be expensive. Fence processing is especially subtle because it blocks later jobs while earlier active jobs drain. Process output is fully buffered into strings, which is simple but can become memory-heavy for verbose child processes.

## Test/Build Signals
Tests should cover queue ordering, fence semantics, abort behavior, zero-thread normalization, successful and failing child processes, merged output handling, and libuv spawn/read failure paths. Build coverage depends on libuv availability and correct platform flags around Windows-specific process options.
