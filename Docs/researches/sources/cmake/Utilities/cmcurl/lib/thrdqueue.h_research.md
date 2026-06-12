# Research: sources/cmake/Utilities/cmcurl/lib/thrdqueue.h

## Purpose
Declares curl's threaded queue abstraction: an asynchronous producer/worker/consumer pipeline built on top of the internal thread pool.

## Important APIs/data structures
- Forward declarations:
  - `struct curl_thrdq`
  - `struct Curl_easy`
- `Curl_thrdq_event`: currently only `CURL_THRDQ_EV_ITEM_DONE`.
- Callback typedefs:
  - `Curl_thrdq_ev_cb()`: notification callback for queue events, possibly from any thread.
  - `Curl_thrdq_item_process_cb()`: worker-side processor for one item.
  - `Curl_thrdq_item_free_cb()`: finalizer for an item, callable from any thread.
  - `Curl_thrdq_item_match_cb()`: predicate used by `Curl_thrdq_clear()`.
- Management APIs:
  - `Curl_thrdq_create()`
  - `Curl_thrdq_destroy()`
  - `Curl_thrdq_send()`
  - `Curl_thrdq_recv()`
  - `Curl_thrdq_clear()`
  - `Curl_thrdq_await_done()`
  - `Curl_thrdq_set_props()`
  - `Curl_thrdq_trace()` in verbose builds

## Control flow
The interface exposes a two-queue lifecycle:
1. Caller submits ownership of an item with `Curl_thrdq_send()`.
2. Internal workers process it asynchronously.
3. Caller retrieves processed items with `Curl_thrdq_recv()` or receives event notifications that an item is ready.

The header also documents special cases:
- `CURLE_AGAIN` from `send` means the pending queue is already full.
- `timeout_ms` only governs time spent stuck in the pending queue.
- `destroy(join=false)` permits running items to continue in detached threads.

## Dependencies
- Includes `curl_setup.h` and `curlx/timediff.h`.
- Exposed only when `USE_THREADS` is enabled.

## Integration points
- Implemented by `thrdqueue.c`.
- Uses `thrdpool.h` internally, though that dependency is hidden from consumers.
- Event callback design makes this usable from poll loops and async orchestration code.

## Risks
- The header explicitly notes that callbacks may run on any thread and without the queue lock held. Callers must not assume thread affinity.
- Ownership transfer rules are strict: on successful `Curl_thrdq_send()`, the queue owns the item; mishandling that contract would cause leaks or double frees.
- `Curl_thrdq_clear()` only affects queued/completed items, not in-flight ones, which may surprise users expecting cancellation semantics.

## Test/build signals
- Build guard: `#ifdef USE_THREADS`.
- No inline tests or compile-time assertions beyond the interface comments.
