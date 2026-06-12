# Research: sources/cmake/Utilities/cmcurl/lib/asyn-ares.c

## Purpose
This file is the c-ares-backed asynchronous DNS resolver implementation for curl. It starts A/AAAA/HTTPS record queries, integrates c-ares socket polling into curl's event loop, and converts completed results into curl DNS cache entries.

## Important APIs/Data Structures
- `struct async_ares_ctx` from `asyn.h` stores the active `ares_channel`, per-family results, overall status, and optional HTTPS RR info.
- Main API functions are `Curl_async_global_init`, `Curl_async_global_cleanup`, `Curl_async_getaddrinfo`, `Curl_async_pollset`, `Curl_async_take_result`, `Curl_async_await`, `Curl_async_get_ai`, `Curl_async_get_https`, and `Curl_async_knows_https`.
- Key callbacks are `async_ares_A_cb`, `async_ares_AAAA_cb`, and `async_ares_rr_done`.
- Helper functions include `async_ares_init`, `async_ares_cleanup`, `async_ares_node2addr`, and the DNS-configuration setters.

## Control Flow
Global init optionally initializes the c-ares library and records the c-ares version. Per-request startup builds an `ares_channel`, installs a socket-state callback for multi-handle wakeup/close tracking, applies user DNS overrides, announces resolver start, and schedules A, AAAA, and optional HTTPS queries by incrementing `async->queries_ongoing`. Pollset integration delegates socket registration and timeouts to `Curl_ares_pollset` and `Curl_ares_timeout_ms`. Completion is callback-driven: each c-ares callback marks its response bit, decrements `queries_ongoing`, stores converted results on success, and leaves `async->done` true when all queries finish. `Curl_async_take_result` runs pending c-ares work, returns `CURLE_AGAIN` while queries remain active, and otherwise builds a `Curl_dns_entry` from the collected address families and optional HTTPS RR payload.

## Dependencies
- Depends on c-ares (`ares.h`) and requires at least 1.16.0, or 1.28.0 for HTTPS RR support.
- Uses curl resolver/cache internals such as `Curl_dnscache_mk_entry2`, `Curl_resolv_announce_start`, `Curl_async_failed`, and HTTPS RR conversion helpers.
- Integrates with curl's progress/time infrastructure through `Curl_expire`, `Curl_timeleft_ms`, and `Curl_pgrsUpdate`.

## Integration Points
- Implements the backend contract defined in `asyn.h`.
- Feeds completed results into curl's shared DNS entry representation so higher layers do not care whether resolution came from c-ares or another backend.
- The `sock_state_cb` notifies the multi layer when c-ares sockets are going away, which is important for socket bookkeeping.
- The DNS option setters bridge user options like custom DNS servers or local bind IPs into c-ares channel configuration.

## Risks
- Channel destruction is used instead of c-ares cancel because of a documented stuck-channel issue; backend correctness depends on that policy being preserved.
- Partial success is possible across A, AAAA, and HTTPS queries, so callers must interpret response bits rather than a single boolean.
- `Curl_async_take_result` cleans stored address results after producing a DNS entry, so result ownership is one-shot.
- HTTPS RR query names differ when the port is not 443, which can be subtle to debug.

## Test/Build Signals
- Version guards and `#error` statements show strong compile-time expectations around c-ares features.
- Verbose tracing of server CSV output and query types indicates backend behavior is meant to be observable in diagnostics.
- Debug-only `CURL_DNS_SERVER` overrides and deterministic timeout logic signal explicit support for targeted resolver testing.
