# Research: sources/cmake/Utilities/cmcurl/lib/cf-https-connect.c

## Purpose
Implements the `HTTPS-CONNECT` connection filter used for HTTPS connections that can race multiple HTTP protocol setups before the final connection stack is committed. Its main job is to choose and drive parallel ALPN-oriented setup attempts such as HTTP/3 and HTTP/2, then keep only the winner and discard the losers.

## Important APIs/Data Structures
- `struct cf_hc_ctx` stores filter state, overall result, HTTPS RR resolution state, eyeballs timers, default transport, and up to two `cf_hc_baller` attempts.
- `struct cf_hc_baller` represents one protocol attempt with its own sub-filter chain, result code, start time, reply timing, transport, ALPN choice, and shutdown flag.
- `Curl_cft_http_connect` is the exported filter type with custom `connect`, `shutdown`, `adjust_pollset`, `query`, `cntrl`, `close`, and `destroy` hooks.
- `Curl_cf_https_setup()` is the file’s public entry point; it inserts this filter for HTTPS schemes when ALPN is enabled.
- Helper selectors such as `cf_hc_get_httpsrr_alpn()`, `cf_hc_get_pref_alpn()`, and `cf_hc_get_first_alpn()` encode version-choice policy.

## Control Flow
- `Curl_cf_https_setup()` validates that the connection is HTTPS with ALPN enabled, then adds the `HTTPS-CONNECT` filter.
- `cf_hc_connect()` drives a small state machine: `CF_HC_RESOLV` -> `CF_HC_INIT` -> `CF_HC_CONNECT` -> `CF_HC_SUCCESS` or `CF_HC_FAILURE`.
- During init, the filter waits for HTTPS RR resolution status, chooses the first ALPN attempt, optionally prepares a second fallback attempt, then starts the first baller by inserting a setup chain after itself.
- In `CF_HC_CONNECT`, the first baller is advanced; once timeout or failure conditions justify it, the second baller starts as well.
- `time_to_start_baller2()` uses soft and hard eyeballs thresholds plus connect reply timing to decide when fallback should launch.
- When one baller finishes successfully, `baller_connected()` moves that baller’s sub-chain into `cf->next`, marks the filter connected, closes/discards competing attempts, and optionally inserts the HTTP/2 switch filter if ALPN negotiated `h2`.
- Query and pollset handlers aggregate state from still-running ballers until one wins; after connection they delegate to the installed winning chain.

## Dependencies
- Uses `cfilters.h` and `connect.h` for generic cfilter orchestration and setup insertion.
- Depends on `cf-dns.h` and `httpsrr.h` for HTTPS RR resolution and ALPN hints.
- Calls `Curl_conn_may_http3()` from `vquic/vquic.h` to validate HTTP/3 viability.
- Integrates with HTTP/2 via `Curl_http2_switch_at()` when nghttp2 is enabled.
- Uses progress/timer helpers from `progress.h` and expiration/poll helpers from `select.h` and `multiif.h`.

## Integration Points
- Sits above the general setup chain and below higher protocol logic; once connected it hands off to the winning transport/TLS/protocol filter chain.
- Reads `data->state.http_neg.{allowed,preferred,wanted}` to honor caller-configured HTTP version policy.
- Uses `CF_QUERY_CONNECT_REPLY_MS`, `CF_QUERY_TIMER_CONNECT`, `CF_QUERY_TIMER_APPCONNECT`, and `CF_QUERY_NEED_FLUSH` on subordinate filters.
- Participates in global connect scheduling by setting `EXPIRE_ALPN_EYEBALLS`.
- Exposes `Curl_cft_http_connect` through the header for registration by connection setup logic.

## Risks
- The file mutates `data->state.http_neg.wanted` when forcing an HTTP/1.1 attempt, so incorrect reuse of negotiation state would be dangerous if callers assumed immutability.
- Two concurrent setup chains mean duplicated socket/TLS/proxy work; cleanup bugs would leak sockets or leave stale error state.
- HTTP/3 eligibility is cached in `checked_h3/check_h3_result`; stale assumptions here could suppress valid fallback or produce misleading failure codes.
- Winner installation assumes `cf->next` is empty before promotion; chain mutation mistakes would corrupt the filter stack.

## Test/Build Signals
- Entire file is compiled only when HTTP support is enabled (`#ifndef CURL_DISABLE_HTTP`).
- HTTP/3-specific behavior depends on `USE_HTTPSRR` and runtime `Curl_conn_may_http3()` success.
- HTTP/2 upgrade insertion is gated by `USE_NGHTTP2`.
- There are no direct unit-test markers in this file; validation signals are mostly compile-time feature guards plus trace-heavy runtime state transitions.
