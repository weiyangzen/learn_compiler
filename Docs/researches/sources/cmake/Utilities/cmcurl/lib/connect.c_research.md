# Research: sources/cmake/Utilities/cmcurl/lib/connect.c

## Purpose
Provides generic connection-level helpers that sit above concrete socket filters: timeout accounting, shutdown timers, address-string conversion, last-connection lookup, connection close semantics, and the default setup filter that incrementally builds a connection stack with DNS, Happy Eyeballs, proxies, HAProxy, and TLS.

## Important APIs/Data Structures
- Timing APIs: `timeleft_now_ms()` (unit-tested), `Curl_timeleft_ms()`, `Curl_shutdown_start()`, `Curl_shutdown_timeleft()`, `Curl_conn_shutdown_timeleft()`, `Curl_shutdown_clear()`, and `Curl_shutdown_started()`.
- Address/lookup helpers: `Curl_addr2string()` and `Curl_getconnectinfo()`.
- Connection close policy API: `Curl_conncontrol()` together with `CONNCTRL_KEEP`, `CONNCTRL_CONNECTION`, and `CONNCTRL_STREAM`.
- `struct cf_setup_ctx` stores default setup-filter state, chosen transport, and SSL mode.
- `Curl_cft_setup` is the generic setup filter type, while `Curl_cf_setup_insert_after()` and `Curl_conn_setup()` are the main public construction helpers.

## Control Flow
- `timeleft_now_ms()` computes the minimum relevant timeout depending on whether the transfer is shutting down, still connecting, or in normal transfer phase.
- Shutdown helpers record per-socket shutdown start times and expose remaining budget to the rest of the framework.
- `Curl_conncontrol()` centralizes the rule for whether a stream close implies whole-connection close, with multiplexed connections treated specially.
- `cf_setup_connect()` is the core setup state machine: it connects any existing subchain, then progressively inserts and connects Happy Eyeballs IP setup, SOCKS proxy, HTTPS proxy/TLS proxy, HTTP CONNECT tunneling, HAProxy preamble, and final SSL as needed.
- Once all required layers are inserted and connected, the setup filter marks itself done; later `cfilters.c` removes it because it is tagged `CF_TYPE_SETUP`.
- `Curl_conn_setup()` chooses the HTTPS-specific setup filter first for HTTPS schemes, otherwise falls back to the generic setup filter, then always adds the DNS filter.

## Dependencies
- Uses `cfilters.h`, `cf-dns.h`, `cf-ip-happy.h`, `cf-socket.h`, `cf-haproxy.h`, `cf-https-connect.h`, SOCKS helpers, proxy helpers, TLS helpers, and HTTP-proxy helpers.
- Integrates with `conncache.h` for `Curl_getconnectinfo()` lookups and with progress/multi helpers for timeout and timer interactions.
- ALPN helper functions are exposed when Alt-Svc or HTTPS RR is enabled.

## Integration Points
- `Curl_conn_setup()` is the principal bridge between connection metadata (`conn`, `data`, scheme, proxy flags) and the cfilter runtime.
- The setup filter is the mechanism that translates connection configuration bits into a concrete filter chain.
- `Curl_getconnectinfo()` relies on connection IDs assigned by the connection pool.
- `Curl_conn_set_multiplex()` informs the multi handle when a connection’s multiplex capability changes.

## Risks
- `cf_setup_connect()` is an ordering-sensitive state machine; inserting proxy, TLS, or HAProxy layers in the wrong order would change wire behavior.
- Timeout accounting mixes operation timeout, connect timeout, and shutdown timeout; mistakes here produce hangs or premature aborts across many protocols.
- `Curl_conncontrol()` is the single writer for `conn->bits.close`; bypassing it elsewhere would undermine connection-lifecycle invariants.
- `Curl_conn_setup()` assumes no preexisting filter chain on the target socket index; callers that violate that precondition risk corrupting the stack.

## Test/Build Signals
- `timeleft_now_ms()` is marked `UNITTEST 1303`.
- Many branches are feature-guarded: HTTP, proxies, SSL, Alt-Svc/HTTPS RR, and UNIX sockets all change available behavior.
- Runtime verification should focus on chain ordering for combinations of SOCKS, HTTPS proxy, CONNECT tunneling, HAProxy, and TLS, plus timeout behavior across connect and shutdown phases.
