# Research: sources/cmake/Utilities/cmcurl/lib/multi.c

## Purpose
Implements curl's multi interface runtime: transfer scheduling, state transitions, socket/timer callback integration, timeout management, pending-queue handling, completion messaging, notification dispatch, and shared transfer-buffer management.

## Important APIs/Data Structures
- `struct Curl_multi` from `multihandle.h` is the central scheduler object, with transfer tables/bitsets, timers, socket callback state, notification queues, caches, and shared buffers.
- `CURLMstate` drives each easy handle through `MSTATE_INIT` to `MSTATE_MSGSENT`.
- `Curl_multi_handle()` allocates and initializes the internal multi handle, including the admin easy handle, caches, wakeup socketpair, event tracking, and notification system.
- Public API entry points here include `curl_multi_add_handle`, `curl_multi_remove_handle`, `curl_multi_perform`, `curl_multi_socket_action`, `curl_multi_wait`, `curl_multi_timeout`, `curl_multi_setopt`, `curl_multi_cleanup`, and `curl_multi_info_read`.
- Internal helpers exposed via `multiif.h` include `Curl_expire*`, `Curl_attach_connection`, `Curl_detach_connection`, `Curl_multi_pollset`, `Curl_multi_mark_dirty`, `Curl_multi_get_easy`, and the shared buffer borrow/release helpers.

## Control Flow
- `Curl_multi_handle()` builds the scheduler state, sizes bitsets/tables, creates the admin handle, initializes caches, and enables wakeup/timer infrastructure.
- Transfers are added into the `xfers` table and move through `multi_runsingle()`, which executes the per-easy state machine. The switch covers setup, connection establishment, protocol connect, DO/DOING/DO_MORE, performing, rate limiting, DONE, and COMPLETED.
- `state_connect()`, `state_do()`, `state_performing()`, and `state_ratelimiting()` contain the main phase-specific logic. They delegate to connection/protocol operations and translate results into state transitions or cleanup.
- `multi_perform()` iterates the `process` set, runs each active transfer once, dispatches queued notifications, removes expired timers, and then updates the application timer callback.
- `multi_socket()` is the socket-driven entry path. It marks transfers interested in a socket as dirty, runs expired timers, processes dirty transfers, reassesses socket subscriptions, dispatches notifications, and refreshes timer state.
- Timeout management is split between per-easy timeout lists and the multi-level splay tree. `Curl_expire_ex()` inserts timers, `multi_mark_expired_as_dirty()` promotes expired transfers into the dirty set, and `Curl_update_timer()` informs the application when the next timeout changes.

## Dependencies
- Pulls in most core subsystems: connection management, transfer I/O, progress, DNS cache, TLS session cache, threaded resolver support, HTTP/2 retry logic, proxy logic, socketpair wakeups, and splay-tree timer management.
- Uses `multi_ev.c` for socket callback bookkeeping and `multi_ntfy.c` for queued multi notifications.
- Uses `uint32_tbl`, `uint32_bset`, and linked-list helpers as its main bookkeeping primitives.

## Integration Points
- Every protocol implementation, including MQTT from `mqtt.c`, runs through the generic state-machine hooks in this file via the `struct Curl_protocol` callback table.
- Application-facing `CURLMOPT_SOCKETFUNCTION`, `CURLMOPT_TIMERFUNCTION`, and notify callbacks are stored here and invoked through `multi_ev` and `Curl_update_timer()`.
- `curl_multi_assign()` delegates socket user-data association to `Curl_multi_ev_assign()`.
- Connection-limit backpressure integrates with the `pending` bitset and `process_pending_handles()`, which requeues blocked transfers when a connection becomes available or multiplexing changes.

## Risks
- This file is highly stateful; bugs in `multistate()` transitions or bitset membership updates can orphan transfers, double-complete them, or leak pending work.
- Callback reentrancy is explicitly guarded by `in_callback` and `in_ntfy_callback`; missing a guard path would allow recursive API entry and corrupt scheduler state.
- Timer behavior depends on both per-transfer lists and the multi splay tree staying synchronized; any mismatch can stall transfers or create busy loops.
- Shared buffer borrowing (`xfer_buf`, `xfer_ulbuf`, `xfer_sockbuf`) assumes single active borrowers per multi; misuse returns `CURLE_AGAIN` and could otherwise create aliasing bugs.
- Cleanup is complex because it must unwind active transfers, connection pools, resolver threads, notifications, and wakeup resources in the right order.

## Test/Build Signals
- Build behavior is feature-dependent: `ENABLE_WAKEUP`, `USE_WINSOCK`, `USE_SSL`, `USE_RESOLV_THREADED`, `USE_LIBPSL`, and protocol-specific compile guards all alter code paths here.
- Debug builds add handle validation, state tracing, transfer-table dumps, and a production warning path.
- The file includes no local `@unittest` markers, but it contains many trace points (`CURL_TRC_M`, `CURL_TRC_TIMER`) and explicit internal assertions, indicating runtime/system tests are important for coverage.
