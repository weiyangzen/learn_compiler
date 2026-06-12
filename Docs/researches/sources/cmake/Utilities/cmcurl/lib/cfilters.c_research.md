# Research: sources/cmake/Utilities/cmcurl/lib/cfilters.c

## Purpose
Provides the generic connection-filter framework runtime: default filter behaviors, filter-chain creation/destruction, connection connect/shutdown/send/recv orchestration, pollset adjustment, query/control fanout, and convenience wrappers for the rest of cmcurl.

## Important APIs/Data Structures
- Default passthrough and no-op implementations such as `Curl_cf_def_shutdown()`, `Curl_cf_def_adjust_pollset()`, `Curl_cf_def_send()`, `Curl_cf_def_recv()`, `Curl_cf_def_query()`, and `Curl_cf_def_cntrl()`.
- Core chain-management APIs: `Curl_cf_create()`, `Curl_conn_cf_add()`, `Curl_conn_cf_insert_after()`, `Curl_conn_cf_discard()`, and `Curl_conn_cf_discard_chain()`.
- Connection-level entry points: `Curl_conn_connect()`, `Curl_conn_close()`, `Curl_conn_shutdown()`, `Curl_conn_adjust_pollset()`, `Curl_conn_flush()`, `Curl_conn_recv()`, and `Curl_conn_send()`.
- Query/control convenience APIs: `Curl_conn_cf_get_socket()`, `Curl_conn_cf_get_transport()`, `Curl_conn_cf_get_ip_info()`, `Curl_conn_get_alpn_negotiated()`, `Curl_conn_get_current_host()`, and event dispatchers like `Curl_conn_ev_data_setup()`.
- `struct cf_io_ctx` is the small adapter used for bufq read/write helper wrappers.

## Control Flow
- Default implementations either delegate to `cf->next` or return conservative defaults, allowing filter authors to override only the hooks they need.
- `Curl_conn_connect()` is the central orchestration loop: it repeatedly flushes pending filter output, invokes the top filter’s `do_connect`, optionally blocks using `Curl_poll`, then on success updates connection info, records timing, logs verbose connection details, and removes connected setup filters.
- `conn_remove_setup_filters()` strips filters marked `CF_TYPE_SETUP` once their job is done so the steady-state chain becomes smaller and simpler.
- `Curl_conn_shutdown()` walks connected, not-yet-shutdown filters and drives non-blocking graceful shutdown with timeout enforcement via `Curl_shutdown_*`.
- `Curl_cf_send()` / `Curl_cf_recv()` and `Curl_conn_send()` / `Curl_conn_recv()` route I/O either through the active connected filter chain or the `connectdata` send/recv callbacks.
- Query/control helpers either ask a chain for one property or broadcast events across both socket indexes, depending on the operation.

## Dependencies
- Uses `urldata.h`, `connect.h`, and `url.h` for connection state and timeout handling.
- Integrates with poll and progress infrastructure via `select.h`, `progress.h`, and `multiif.h`.
- Uses `conncache.h` and connection helper routines to resolve socket identity, SSL state, and stream limits.
- Uses buffer-queue helpers indirectly through `Curl_bufq_*` wrappers.

## Integration Points
- Every concrete cfilter implementation depends on this file’s chain conventions and helper APIs.
- Generic connection management calls `Curl_conn_connect()` after `Curl_conn_setup()` has installed a chain.
- Higher layers use the query/control wrappers to inspect negotiated ALPN, transport, SSL info, pending data, and remote host context without coupling to concrete filter types.
- The file defines the lifecycle behavior that setup filters such as `HAPPY-EYEBALLS`, `HTTPS-CONNECT`, proxy filters, and TLS filters rely on.

## Risks
- This is the coordination layer for all filters, so subtle mistakes here can break every transport and protocol path at once.
- `conn_remove_setup_filters()` destroys connected setup filters in place; any filter that still expects to receive steady-state callbacks after connect would violate framework assumptions.
- Query/control fanout depends on convention rather than strict typing, so event/query number mismatches can silently produce incorrect behavior.
- The framework mixes chain traversal before and after connection, which makes invariants around `connected`, `shutdown`, and `next` especially sensitive.

## Test/Build Signals
- `UNITTEST 2600` exposes `cf_def_close()` in test builds.
- The code is rich in `DEBUGASSERT`, verbose tracing, and helper queries for timing and connection state, which are strong runtime validation signals.
- Integration coverage should include blocking and non-blocking connect, setup-filter removal, flush-before-connect cases, and graceful shutdown timeout handling.
