# Research: sources/ccache/src/ccache/util/threadpool.hpp
## Purpose
This header declares a bounded-queue worker thread pool with both fire-and-forget and future-returning enqueue paths.

## Important APIs/Data Structures
Core members are the worker vector, task queue, queue-size limit, shutdown flag, mutex, and two condition variables. Public APIs are the constructor, destructor, `enqueue_detach`, templated `enqueue`, and `shut_down`.

## Control Flow
The template `enqueue` wraps work in a `std::packaged_task`, hands execution to `enqueue_detach`, and returns the future immediately. Runtime worker coordination and deadlock avoidance are implemented in `threadpool.cpp`.

## Dependencies
It depends on `noncopyable.hpp` and standard concurrency primitives such as threads, futures, mutexes, queues, and condition variables.

## Integration Points
Any parallelizable ccache subsystem can use this pool instead of rolling its own thread management. The API supports both detached side effects and value-returning tasks.

## Risks
Because enqueueing can block on a full queue, the implementation must handle re-entrant enqueue from worker threads carefully. Shutdown semantics also matter because tasks can be silently dropped after shutdown starts.

## Test/Build Signals
The queue bound, future-returning template, and shutdown path are the main behavior signals. Build success depends on standard-library threading support.
