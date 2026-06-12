# Research: sources/cmake/Utilities/cmcurl/lib/thrdpool.c

## Purpose
Implements a reusable worker-thread pool used by libcurl subsystems that need background processing under `USE_THREADS`. It manages thread lifecycle, idle shrinking, callback-driven work acquisition/processing/return, and safe teardown with either join or detach semantics.

## Important APIs/data structures
- `struct curl_thrdpool`: owns pool-wide state:
  - thread list `slots`
  - zombie list `zombies`
  - mutex/condition variables
  - work callbacks `fn_take`, `fn_process`, `fn_return`
  - thread-count limits and idle timeout
  - abort/detach flags and reference count
- `struct thrdslot`: per-thread bookkeeping:
  - thread handle
  - per-thread condition variable
  - `idle` / `running` flags
  - work description and timeout for tracing
  - start timestamp and generated worker id
- Key public APIs:
  - `Curl_thrdpool_create()`
  - `Curl_thrdpool_destroy()`
  - `Curl_thrdpool_signal()`
  - `Curl_thrdpool_await_idle()`
  - `Curl_thrdpool_set_props()`
  - `Curl_thrdpool_trace()` under `CURLVERBOSE`
- Core internal helpers:
  - `thrdslot_run()`: worker main loop
  - `thrdslot_start()`: spawns one thread and links it into the pool
  - `thrdpool_signal()`: wakes idle threads and/or grows the pool
  - `thrdpool_join_zombies()`: joins exited threads outside the list iteration path
  - `thrdpool_unlink()`: reference-counted final destruction path

## Control flow
`Curl_thrdpool_create()` allocates the pool, initializes locks/lists, stores the callback set, and delegates initial thread creation to `Curl_thrdpool_set_props()`. Each thread starts in `thrdslot_run()`:
- It holds the pool lock while asking `fn_take()` for work.
- If an item is returned, it releases the lock, calls `fn_process(item)`, reacquires the lock, and returns the item through `fn_return()`.
- If no work is available, it marks itself idle, signals pool waiters, and sleeps either indefinitely or with an idle timeout when the pool is above `min_threads`.
- If aborted or if there are too many threads after reconfiguration, it exits through `thrdslot_done()`, moves itself to the zombie list, and eventually gets joined/freed.

External producers call `Curl_thrdpool_signal()` with the number of tasks believed to be ready. That method joins zombies, wakes idle workers, and spawns additional threads up to `max_threads` as needed.

`Curl_thrdpool_destroy()` sets `aborted`, optionally waits until all slots drain (`join == true`), joins zombies, detaches remaining live threads when not joining, and then releases the final pool reference through `thrdpool_unlink()`.

## Dependencies
- Requires `USE_THREADS`.
- Uses curl threading primitives from `curl_threads.h`.
- Uses intrusive linked lists from `llist.h`.
- Uses time helpers from `curlx/timeval.h`.
- Uses curl allocation helpers and `CURLcode`.
- Verbose tracing depends on `curl_trc.h` and `urldata.h`.

## Integration points
- Serves as the execution backend for `thrdqueue.c`, which adapts queue semantics onto the pool callbacks.
- Callback contract is generic enough for other subsystems to supply their own item sources and completion handling.
- `Curl_thrdpool_trace()` integrates with curl's trace feature flags to expose pool health in verbose builds.

## Risks
- The callback model requires strict lock discipline: `fn_take()` and `fn_return()` run under the pool lock, while `fn_process()` runs outside it. Callers that violate that assumption can deadlock or corrupt shared state.
- The pool uses reference counting to delay final free until all worker exits are accounted for. Refcount mistakes would become use-after-free or leaks.
- Destroy-with-detach keeps background work running after the pool object is torn down; `fn_return()` must handle `user_data == NULL` safely or item cleanup will be wrong.
- Idle timeout handling depends on accurate slot counts and condition signaling. Any missed wakeup affects latency or causes threads to linger unnecessarily.

## Test/build signals
- Entire implementation is behind `#ifdef USE_THREADS`.
- Verbose-mode runtime inspection is available via `Curl_thrdpool_trace()`.
- No dedicated unit-test markers appear in this file; validation is likely indirect through higher-level threaded subsystems.
