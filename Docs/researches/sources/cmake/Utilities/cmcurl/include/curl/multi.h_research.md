# Research: sources/cmake/Utilities/cmcurl/include/curl/multi.h

## Purpose
`multi.h` declares libcurl’s multi interface: a caller-driven evented API for managing many easy handles concurrently in one thread while integrating with `select`, `poll`, or socket-callback based loops.

## Important APIs/data structures
- Opaque multi handle and status types: `CURLM`, `CURLMcode`, `CURLMSG`.
- Completion message carrier: `struct CURLMsg`.
- Poll abstraction: `struct curl_waitfd`, `CURL_WAIT_POLLIN`, `CURL_WAIT_POLLPRI`, `CURL_WAIT_POLLOUT`.
- Socket event symbols: `CURL_POLL_*`, `CURL_CSELECT_*`, `CURL_SOCKET_TIMEOUT`.
- Core lifecycle: `curl_multi_init`, `curl_multi_add_handle`, `curl_multi_remove_handle`, `curl_multi_cleanup`.
- Event loop helpers: `curl_multi_fdset`, `curl_multi_wait`, `curl_multi_poll`, `curl_multi_waitfds`, `curl_multi_wakeup`, `curl_multi_timeout`, `curl_multi_perform`, `curl_multi_socket_action`, deprecated `curl_multi_socket` and `curl_multi_socket_all`.
- Result/inspection: `curl_multi_info_read`, `curl_multi_strerror`, `curl_multi_get_handles`, `curl_multi_get_offt`.
- Configuration: `CURLMoption`, `curl_multi_setopt`, `curl_multi_assign`.
- Callback types: `curl_socket_callback`, `curl_multi_timer_callback`, `curl_push_callback`, `curl_notify_callback`.
- HTTP/2 server-push helpers: `struct curl_pushheaders`, `curl_pushheader_bynum`, `curl_pushheader_byname`, `CURL_PUSH_*`.

## Control flow
The intended flow is explicit: create a multi handle, add configured easy handles, and drive progress from the application’s own event loop. Applications can either call `curl_multi_perform` opportunistically, poll libcurl’s file descriptors via `curl_multi_fdset`/`curl_multi_wait`/`curl_multi_poll`, or adopt the higher-scale socket API by registering `CURLMOPT_SOCKETFUNCTION` and `CURLMOPT_TIMERFUNCTION` and then calling `curl_multi_socket_action` when notified. Completed transfers are drained through `curl_multi_info_read`, which returns lightweight `CURLMsg` records and leaves detailed inspection to `curl_easy_getinfo` on the referenced easy handle.

## Dependencies
- Includes `curl.h`, despite the comment noting that `curl.h` already includes `multi.h`.
- Reuses shared types from `curl.h`: `CURL`, `CURLcode`, `curl_socket_t`, `curl_off_t`, `CURL_EXTERN`, and the `CURLOPT` enum-construction macro for `CURLMoption`.

## Integration points
- The multi interface composes easy handles created/configured through `easy.h`.
- Socket and timer callbacks connect libcurl scheduling into external reactors.
- `curl_multi_assign` lets the application bind its own socket state to libcurl-managed sockets.
- Push callbacks integrate HTTP/2 server push policy decisions into the event loop.
- Notify callbacks (`CURLMOPT_NOTIFYFUNCTION`) provide a lighter-weight hook for message availability and easy-handle completion.

## Risks
- The header explicitly warns against recursive API use from inside callbacks with `CURLM_RECURSIVE_API_CALL`.
- `curl_multi_perform` returning `CURLM_OK` does not imply each transfer succeeded; per-transfer errors surface later through `CURLMsg.data.result`.
- Deprecated socket entry points are still present through compatibility macros, which can hide whether code is using the modern `curl_multi_socket_action` path.
- Parallelism and cache-related settings (`MAX_TOTAL_CONNECTIONS`, `NETWORK_CHANGED`, concurrent streams, quick exit) can alter connection reuse semantics substantially if mis-set.

## Test/build signals
- The presence of `CURLMOPT_NOTIFYFUNCTION`, `curl_multi_notify_enable`, and `curl_multi_get_offt` shows this vendored version includes newer observability features.
- `curl_multi_waitfds` and `curl_multi_poll` provide dedicated polling APIs for portability tests independent of `fd_set`.
- The comments and enums define clear event-loop tests: add/remove handles, wake a blocked poll, drain completion messages, and validate socket callback sequencing.
