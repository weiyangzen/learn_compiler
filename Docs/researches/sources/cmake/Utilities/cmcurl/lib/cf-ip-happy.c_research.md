# Research: sources/cmake/Utilities/cmcurl/lib/cf-ip-happy.c

## Purpose
Implements the Happy Eyeballs IP connection filter that races address-family and address candidates using transport-specific socket filters. It abstracts parallel TCP/UDP/QUIC/UNIX connect attempts so the rest of the stack sees a single winning IP-level connection.

## Important APIs/Data Structures
- `struct transport_provider transport_providers[]` maps transport identifiers such as `TRNSPRT_TCP` and `TRNSPRT_QUIC` to factory functions like `Curl_cf_tcp_create()`.
- `struct cf_ai_iter` iterates resolved addresses by family using `Curl_conn_dns_get_ai()`.
- `struct cf_ip_attempt` tracks one concrete address attempt, its created sub-filter chain, timers, result, OS error, and whether the outcome is connected, shutdown, or inconclusive.
- `struct cf_ip_ballers` owns the running-attempt list, winning attempt, iterators, concurrency limit, and delay policy.
- `struct cf_ip_happy_ctx` stores filter state, selected transport/factory, DNS readiness, and the current `cf_ip_ballers`.
- Public surface is `Curl_cft_ip_happy` plus `cf_ip_happy_insert_after()`.

## Control Flow
- `cf_ip_happy_insert_after()` selects a transport-specific sub-filter factory and inserts the `HAPPY-EYEBALLS` setup filter after an existing filter.
- `cf_ip_happy_connect()` runs a three-state machine: `SCFST_INIT` -> `SCFST_WAITING` -> `SCFST_DONE`.
- During init, it verifies time left, initializes the baller set, and prepares IPv4/IPv6 or UNIX iterators.
- `cf_ip_ballers_run()` is the core scheduler: it advances all running attempts, promotes the first successful attempt to `winner`, launches new attempts after `happy_eyeballs_timeout`, alternates families when possible, prunes concurrency, and can restart inconclusive attempts.
- Once `is_connected()` sees a winner, `cf_ip_happy_connect()` installs the winner’s sub-filter chain into `cf->next`, clears other attempts, marks the filter connected, updates timers, and increments `data->info.numconnects`.
- Query, shutdown, data-pending, and pollset hooks aggregate behavior across running attempts until connection completes, then delegate to the winner.

## Dependencies
- Depends on `connect.h` and `cfilters.h` for timers, transport helpers, and cfilter APIs.
- Uses DNS interfaces from `cf-dns.h` and `Curl_conn_dns_result()` / `Curl_conn_dns_get_ai()`.
- Uses socket-address conversion from `cf-socket.h`.
- Pulls in QUIC support factories from `vquic/vquic.h` when HTTP/3 is enabled.
- Uses progress, timer, and expiration helpers from `progress.h`, `multiif.h`, and `select.h`.

## Integration Points
- Generic setup in `connect.c` inserts this filter before proxy/TLS layers so Happy Eyeballs resolves the raw IP path first.
- Each attempt delegates actual connect mechanics to transport-specific subfilters created by `Curl_cf_tcp_create()`, `Curl_cf_udp_create()`, `Curl_cf_quic_create()`, or `Curl_cf_unix_create()`.
- Query handlers expose aggregate metrics like earliest reply time and max connect/appconnect timestamps to higher layers.
- Failure reporting is user-facing: `is_connected()` formats final connection errors with host, port, proxy, and elapsed time.

## Risks
- Parallel attempt management is list-heavy and mutation-heavy; bugs here can leak subfilters, lose the winner, or double-free restarted attempts.
- Inconclusive restart logic intentionally clears earlier failure state, which can make diagnosis harder if a deeper transport bug exists.
- Behavior depends on DNS readiness and timer scheduling; starvation or incorrect expiry handling could serialize what should be parallel fallback.
- The transport-provider table is conditionally compiled, so unsupported transports can fail at runtime if caller configuration and build features disagree.

## Test/Build Signals
- `UNITTEST 2600` support exists for swapping transport providers via `debug_set_transport_provider()`.
- QUIC path availability is gated by `!CURL_DISABLE_HTTP && USE_HTTP3`; UDP is gated by `!CURL_DISABLE_TFTP`; UNIX sockets by `USE_UNIX_SOCKETS`.
- The file contains many trace points around timing, retries, and restarts, which are useful runtime verification signals even without dedicated test cases in this file.
