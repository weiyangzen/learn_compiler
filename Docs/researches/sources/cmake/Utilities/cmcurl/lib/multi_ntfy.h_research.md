# Research: sources/cmake/Utilities/cmcurl/lib/multi_ntfy.h

## Purpose
Declares the internal queued-notification subsystem used by curl's multi handle and provides convenience macros for conditional event enqueueing.

## Important APIs/Data Structures
- `struct curl_multi_ntfy`: stores the application notify callback/data, enabled-type bitset, chunked queue head/tail, failure status, and `has_entries` flag.
- Lifecycle declarations: `Curl_mntfy_init()`, `Curl_mntfy_resize()`, `Curl_mntfy_cleanup()`.
- Control declarations: `Curl_mntfy_enable()`, `Curl_mntfy_disable()`, `Curl_mntfy_add()`, and `Curl_mntfy_dispatch_all()`.
- `CURLM_NTFY(d, t)`: macro that queues a notification only if the easy handle, multi handle, and notify callback are present.
- `CURL_MNTFY_HAS_ENTRIES(m)`: macro exposing the queue non-empty flag.

## Control Flow
- No executable logic beyond macros lives in the header.
- The macro layer ensures producers can raise notifications cheaply without duplicating callback-availability checks.

## Dependencies
- Includes `uint-bset.h` because `struct curl_multi_ntfy` embeds a `uint32_bset`.
- Relies on external definitions for `curl_notify_callback`, `CURLMcode`, and the opaque `struct mntfy_chunk`.

## Integration Points
- `multihandle.h` embeds `struct curl_multi_ntfy` directly in `struct Curl_multi`.
- `multi.c` uses the macros and function declarations to queue and dispatch notifications around transfer state transitions.
- `multi_ntfy.c` provides the implementation for every symbol declared here.

## Risks
- The `CURLM_NTFY` macro depends on `data->multi` being valid; producers must not use it after detaching the easy handle from its multi.
- Because the queue internals are opaque here, any field layout change in `multi_ntfy.c` must remain synchronized with this header.

## Test/Build Signals
- No unit markers or tests are defined in the header.
- The header's main build signal is the embedded `BIT(has_entries)` and opaque chunk pointer layout, which must match the implementation and any generated ABI expectations inside the library.
