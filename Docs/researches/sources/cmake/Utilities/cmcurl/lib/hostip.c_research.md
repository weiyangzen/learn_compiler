# Research: sources/cmake/Utilities/cmcurl/lib/hostip.c

## Purpose
`hostip.c` is the resolver orchestration layer for libcurl. It sits above concrete IPv4/IPv6/async backends, applies policy (cache lookup, `.onion` rejection, localhost/literal shortcuts, DoH selection, timeout handling), manages async resolve objects, and normalizes results into the DNS cache.

## Important APIs/data structures
- `Curl_resolv_dns_queries()`: maps libcurl's IP preference into `CURL_DNSQ_*` query bits.
- `Curl_printable_address()`, `Curl_host_is_ipnum()`, `Curl_probeipv6()`: utility helpers for address handling and IPv6 capability probing.
- `Curl_resolv(...)`: main entry point; may return immediate success, async-in-progress (`CURLE_AGAIN`), or failure.
- `Curl_resolv_blocking(...)`: blocking convenience wrapper that waits on async backends when needed.
- `Curl_resolv_announce_start(...)`: invokes the user-provided `resolver_start` callback.
- Async management APIs: `Curl_async_get`, `Curl_resolv_take_result`, `Curl_resolv_pollset`, `Curl_resolv_destroy`, `Curl_resolv_shutdown_all`, `Curl_resolv_destroy_all`, plus HTTPS RR accessors when enabled.
- `Curl_resolv_unix(...)`: turns a Unix domain socket path into a DNS-entry-like address object.

## Control flow
The main flow is `Curl_resolv()` -> `hostip_resolv()`. `Curl_resolv()` first normalizes timeout behavior, optionally routing synchronous builds through the SIGALRM timeout wrapper when permitted. `hostip_resolv()` then rejects `.onion` names, checks the DNS cache, handles negative-cache hits, and only starts fresh resolution on cache miss.

`hostip_resolv_start()` contains the backend decision tree. It short-circuits literal IPs and localhost variants into synthetic `Curl_addrinfo` chains, optionally launches DoH, rejects impossible query requests (for example AAAA-only when IPv6 probing says no stack is available), and then dispatches to either async resolution (`Curl_async_getaddrinfo`) or synchronous `Curl_sync_getaddrinfo`. Successful address results are converted into `Curl_dns_entry` objects; async-in-progress results are linked into `data->state.async` with a generated resolve id.

Result completion goes through `Curl_resolv_take_result()`, which rechecks the DNS cache first, then drains backend results, adds positive results to the cache, and inserts negative cache entries for hard resolution failures. The blocking wrapper simply calls the common path and, if needed, waits via `Curl_async_await()` then destroys the async record.

## Dependencies
- DNS cache and entry management from `dnscache.h`.
- Optional DoH and HTTPS RR support via `doh.h` and `httpsrr.h`.
- Async resolver backend hooks (`Curl_async_*`) supplied by ares/threaded implementations not in this file.
- Connection/progress/multi state from `urldata.h`, `multiif.h`, `progress.h`.
- Address helpers from `curl_addrinfo.h`, `curlx/inet_ntop.h`, `curlx/inet_pton.h`.
- Timeout/signaling support from system headers when `USE_ALARM_TIMEOUT` is enabled.

## Integration points
- Called by higher-level connection setup code whenever a host or proxy name must be resolved.
- Feeds and consumes the shared DNS cache, including negative entries.
- Cooperates with DoH, HTTPS RR, multi-handle pollsets, and application callbacks.
- Supplies synthetic loopback and Unix-socket results without external resolver calls.

## Risks
- The SIGALRM timeout path is explicitly nonportable and not thread-safe beyond the global lock; the source comments call out that execution resumes inside signal-handler context.
- Resolver behavior varies heavily by compile-time backend (`CURLRES_SYNCH`, `CURLRES_ASYNCH`, DoH, Unix sockets), so debugging a failure requires knowing the active build.
- Negative caching can preserve transient failures until cache eviction logic elsewhere clears them.
- Async resolve ids wrap around; comments note collisions are unlikely, but correctness depends on easy-handle-local bookkeeping.

## Test/build signals
- Dense compile-time branching is the main build signal: synchronous vs async resolver, DoH, HTTPS RR, Unix sockets, IPv6 probing, and alarm timeouts all change behavior.
- Debug hooks include `Curl_resolv_query_str()` and the `CURL_DBG_RESOLV_FAIL_IPV6` environment variable.
- Callback invocation through `resolver_start` and cache-hit logging provide observable runtime checkpoints for integration tests.
