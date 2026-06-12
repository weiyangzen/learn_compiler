# Research: sources/cmake/Utilities/cmcurl/lib/cf-dns.c

## Purpose
This file implements curl's DNS connection filter. It inserts name resolution into the connection-filter chain so nonblocking connection setup can start with cached, synchronous, or asynchronous DNS results while exposing partial answers to downstream filters.

## Important APIs/Data Structures
- `struct cf_dns_ctx` stores the target host, port, query types, transport, resolver result IDs, cached `Curl_dns_entry`, and several mode bits.
- Main exported functions are `Curl_cf_dns_add`, `Curl_cf_dns_insert_after`, `Curl_conn_dns_result`, `Curl_cf_dns_get_ai`, `Curl_conn_dns_get_ai`, `Curl_conn_dns_get_https`, and `Curl_conn_dns_resolved_https`.
- `Curl_cft_dns` is the filter type registered with connect/close/poll/control hooks.
- Key internals are `cf_dns_start`, `cf_dns_ready_to_connect`, `cf_dns_connect`, and the reporting helpers.

## Control Flow
Filter creation records what should be resolved and whether a DNS entry is already available. On first `do_connect`, `cf_dns_connect` starts resolution unless a cached entry was provided. If the lookup completes immediately, the filter stores the `Curl_dns_entry`; otherwise it repeatedly calls `Curl_resolv_take_result` until resolution or a terminal error occurs. Once a DNS entry is available, it announces timing and verbose address details once, then decides whether downstream connection attempts can start. That readiness check allows early connect when enough answers exist or after a short delay, but can force full completion when `complete_resolve` is set. On successful handoff to the next filter, it destroys the async resolve handle while keeping the resolved DNS entry alive as needed.

## Dependencies
- Depends on curl DNS/cache APIs (`Curl_resolv`, `Curl_resolv_take_result`, `Curl_resolv_pollset`, `Curl_dns_entry_link/unlink`).
- Uses connection-filter infrastructure from `cfilters.h` and connection metadata from `connect.h`/`urldata.h`.
- Optional HTTPS RR reporting depends on `httpsrr.h`.
- Supports Unix domain socket resolution through `Curl_resolv_unix`.

## Integration Points
- Sits at the top of a connection's filter chain or can be inserted mid-chain for staged proxy/SOCKS resolution flows.
- Exposes in-progress address families and HTTPS RR data to later filters, allowing Happy Eyeballs or HTTPS RR-aware connect logic to start before every query is fully complete.
- Marks `conn->bits.dns_resolved` and the name lookup timer for `FIRSTSOCKET`, tying DNS completion into transfer metrics.

## Risks
- The early-connect policy intentionally proceeds before all answers are available after `CURL_HEV3_RESOLVE_DELAY_MS`, which improves latency but complicates reasoning about address completeness.
- `CF_CTRL_DATA_DONE` must unlink retained DNS entries on failed connects; otherwise the filter would hold stale cache references.
- Proxy, Unix-socket, and direct-host resolution paths share one context type, so flag initialization must stay correct.

## Test/Build Signals
- The existence of `complete_resolve` and partial-answer accessors indicates this filter is designed for nuanced async connection strategies, not just a blocking lookup wrapper.
- Verbose reporting of IPv4, IPv6, and HTTPS RR outputs shows that operator-facing diagnostics are part of expected behavior.
