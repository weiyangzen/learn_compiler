# Research: sources/cmake/Utilities/cmcurl/lib/thrdpool.h

## Purpose
Defines the public callback contract and lifecycle APIs for curl's internal worker-thread pool abstraction.

## Important APIs/data structures
- Forward declarations:
  - `struct curl_thrdpool`
  - `struct Curl_easy`
- Callback typedefs:
  - `Curl_thrdpool_take_item_cb()`: called under the pool lock to dequeue or expose the next unit of work.
  - `Curl_thrdpool_process_item_cb()`: runs outside the pool lock to execute the work item.
  - `Curl_thrdpool_return_item_cb()`: called under the pool lock after processing, or with `user_data == NULL` when the pool has been destroyed.
- Pool management APIs:
  - `Curl_thrdpool_create()`
  - `Curl_thrdpool_destroy()`
  - `Curl_thrdpool_signal()`
  - `Curl_thrdpool_await_idle()`
  - `Curl_thrdpool_set_props()`
  - `Curl_thrdpool_trace()` in verbose builds

## Control flow
The header establishes a three-stage processing contract:
1. Producer-side logic exposes work through `fn_take`.
2. Pool workers process items through `fn_process`.
3. Completion is routed back through `fn_return`.

Callers are expected to create the pool, signal available work, optionally wait for idleness, and destroy the pool with either join or detach semantics depending on shutdown requirements.

## Dependencies
- Includes `curl_setup.h` and `curlx/timediff.h`.
- Entire surface is only available when `USE_THREADS` is defined.

## Integration points
- Directly consumed by `thrdpool.c`.
- `thrdqueue.c` is a concrete adapter layer built on top of this API.
- Verbose tracing accepts `struct Curl_easy *` so traces can integrate with per-transfer logging configuration.

## Risks
- The documentation in this header is part of the correctness contract. Misunderstanding which callbacks run under the lock versus outside it would cause concurrency bugs in users of the API.
- `Curl_thrdpool_destroy(..., join = false)` explicitly allows callbacks to see `user_data == NULL`; callers must implement that cleanup path.

## Test/build signals
- Build gate: `#ifdef USE_THREADS`.
- No inline tests, but the comments specify behavioral contracts that higher-level threaded tests must respect.
