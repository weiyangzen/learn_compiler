# Research: sources/cmake/Utilities/cmcurl/lib/thrdqueue.c

## Purpose
Builds a queue abstraction on top of `thrdpool.c`: producers enqueue items, worker threads process them asynchronously, and consumers later retrieve completed items from a receive queue. The file also supports queue length limits, timeout while waiting in the send queue, item filtering, and optional event callbacks.

## Important APIs/data structures
- `struct curl_thrdq`: owns
  - queue name
  - mutex/condition state
  - `sendq` for pending items
  - `recvq` for completed or timed-out items
  - backing `struct curl_thrdpool *tpool`
  - item lifecycle callbacks `fn_free`, `fn_process`, `fn_event`
  - queue length cap `send_max_len`
- `struct thrdq_item`: wraps one user item with description, timeout metadata, and callback pointers.
- Key public functions:
  - `Curl_thrdq_create()`
  - `Curl_thrdq_destroy()`
  - `Curl_thrdq_send()`
  - `Curl_thrdq_recv()`
  - `Curl_thrdq_clear()`
  - `Curl_thrdq_await_done()`
  - `Curl_thrdq_set_props()`
  - `Curl_thrdq_trace()` under `CURLVERBOSE`
- Thread-pool adapter callbacks:
  - `thrdq_tpool_take()`
  - `thrdq_tpool_process()`
  - `thrdq_tpool_return()`

## Control flow
`Curl_thrdq_create()` allocates the queue object, initializes `sendq` and `recvq`, and creates a backing thread pool whose callbacks point back into this file.

Producer path:
- `Curl_thrdq_send()` validates queue state and timeout, wraps the user item in `thrdq_item_create()`, appends it to `sendq`, then signals the pool outside the lock.

Worker acquisition path:
- `thrdq_tpool_take()` runs under the pool lock but acquires the queue lock internally. It removes the oldest pending item from `sendq`.
- If an item's queue wait timeout has expired before processing starts, it is moved directly to `recvq` and an `ITEM_DONE` event is emitted without processing.
- Otherwise the item description and remaining timeout are reported back to the pool for tracing.

Completion path:
- `thrdq_tpool_process()` invokes the item's process callback outside locks.
- `thrdq_tpool_return()` either destroys the item immediately if the queue or pool is shutting down, or appends it to `recvq` and emits an `ITEM_DONE` event.
- `Curl_thrdq_recv()` transfers ownership of the oldest completed item back to the caller.

Shutdown and maintenance:
- `Curl_thrdq_clear()` removes matching items from both pending and completed queues, but cannot touch in-flight work.
- `Curl_thrdq_destroy()` marks the queue aborted and delegates thread shutdown to the pool.

## Dependencies
- Requires `USE_THREADS`.
- Uses `thrdpool.h` as the execution backend.
- Uses intrusive lists from `llist.h`, locks/conds from `curl_threads.h`, and timing helpers from `curlx/timeval.h`.
- Uses curl allocation helpers and `CURLcode`.

## Integration points
- Provides a higher-level API than `thrdpool.c` for subsystems that want message-queue semantics instead of raw callback-driven worker management.
- Event callback `fn_event` lets external owners wake poll loops or trigger bookkeeping when completed items appear.
- `Curl_thrdq_trace()` layers queue visibility on top of `Curl_thrdpool_trace()`.

## Risks
- Timeouts only apply while an item is still sitting in `sendq`; once a worker takes it, timeout enforcement is up to the processing code or outer observers.
- `Curl_thrdq_clear()` cannot remove work currently being processed, so callers must tolerate late completions for recently cleared items.
- Queue event callbacks run unlocked and may occur from arbitrary threads. Consumers must treat them as cross-thread notifications only.
- `Curl_thrdq_send()` intentionally cannot surface signaling failures after ownership has transferred; that avoids double ownership but can hide wakeup issues.

## Test/build signals
- Entire implementation is conditional on `USE_THREADS`.
- Verbose build support exposes both queue contents and worker status.
- No explicit unit-test markers are present here; correctness depends on threaded integration tests or higher-level components.
