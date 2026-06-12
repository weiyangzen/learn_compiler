# Research: sources/cmake/Utilities/cmcurl/lib/multi_ntfy.c

## Purpose
Implements queued multi-handle notifications. It records notification events during transfer processing and dispatches them later in a controlled, non-recursive pass.

## Important APIs/Data Structures
- `struct mntfy_entry`: queued item containing transfer ID (`mid`) and notification type.
- `struct mntfy_chunk`: fixed-size chunked queue node with read/write offsets and an array of `CURL_MNTFY_CHUNK_SIZE` entries.
- `Curl_mntfy_init()`, `Curl_mntfy_resize()`, and `Curl_mntfy_cleanup()`: lifecycle management.
- `Curl_mntfy_enable()` / `Curl_mntfy_disable()`: manipulate the enabled notification bitset.
- `Curl_mntfy_add()`: appends a notification if a callback is registered and the type is enabled.
- `Curl_mntfy_dispatch_all()`: drains queued notifications and propagates callback failure.

## Control Flow
- Initialization zeros the queue state and initializes the enabled-type bitset.
- `Curl_mntfy_add()` is called during transfer processing; it allocates a tail chunk on demand, appends `(mid, type)`, and sets `has_entries`.
- `Curl_mntfy_dispatch_all()` marks the multi as being inside a notification callback, then drains chunks in order.
- `mntfy_chunk_dispatch_all()` resolves each `mid` back to a `Curl_easy` via `Curl_multi_get_easy()` and invokes the application's notify callback only if the type is still enabled.
- Dispatch is resilient to reentrant queue growth: callbacks may enqueue new notifications, and the outer loop keeps draining until the queue is empty or an out-of-memory failure has to be returned.

## Dependencies
- Uses `multihandle.h` for access to `struct Curl_multi` state and the embedded admin handle.
- Uses `multiif.h` for `Curl_multi_get_easy()`.
- Uses `uint32_bset` for enabled notification types and curl allocation helpers for chunk management.

## Integration Points
- `multi.c` invokes `Curl_mntfy_dispatch_all()` after processing active or dirty transfers and exposes enable/disable wrappers through public multi APIs.
- `multistate()` in `multi.c` raises `CURLMNOTIFY_EASY_DONE` via the `CURLM_NTFY` macro defined in `multi_ntfy.h`.
- The admin easy handle is used as the dispatch target when a queued notification uses `mid == 0`.

## Risks
- Queue growth is chunk-based and unbounded until memory pressure occurs; on allocation failure the module records `CURLM_OUT_OF_MEMORY` and defers that error until dispatch.
- Notifications are resolved by transfer ID at dispatch time, so handles removed before dispatch are silently skipped.
- Reentrancy is intentionally limited by `in_ntfy_callback`; callers must respect that guard to avoid recursive multi API calls.

## Test/Build Signals
- Extensive trace logging via `CURL_TRC_M` documents queue add/dispatch behavior.
- No local `@unittest` markers are present.
- The enabled notification bitset is resized against `CURLMNOTIFY_EASY_DONE + 1`, which is an important build-time contract with the notification enum range.
