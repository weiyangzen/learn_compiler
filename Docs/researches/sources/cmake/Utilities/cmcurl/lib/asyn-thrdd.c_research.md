# Research: sources/cmake/Utilities/cmcurl/lib/asyn-thrdd.c

## Purpose
This file implements curl's threaded asynchronous resolver backend. It queues hostname lookups to a shared thread pool, harvests results back into the multi loop, and optionally runs HTTPS RR queries through a small c-ares side channel.

## Important APIs/Data Structures
- `struct async_thrdd_item` is the queued work/result object holding hostname, port, query type, resolved `Curl_addrinfo`, and error metadata.
- `struct async_thrdd_ctx` from `asyn.h` stores the active A/AAAA result items and optional HTTPS RR c-ares channel.
- Main APIs include `Curl_async_global_init`, `Curl_async_global_cleanup`, `Curl_async_getaddrinfo`, `Curl_async_pollset`, `Curl_async_take_result`, `Curl_async_await`, `Curl_async_get_ai`, `Curl_async_get_https`, `Curl_async_thrdd_multi_init`, `Curl_async_thrdd_multi_process`, and destruction helpers.
- Work execution happens in `async_thrdd_item_process`, and multi-thread queue integration uses `Curl_thrdq_*`.

## Control Flow
Request startup creates one or more `async_thrdd_item` objects and sends them to the multi handle's resolver thread queue, incrementing `queries_ongoing` per queued family. Worker threads execute `async_thrdd_item_process`, using `Curl_getaddrinfo_ex` when available or `Curl_ipv4_resolve_r` otherwise, and return the filled item to the queue. The multi-thread consumer `Curl_async_thrdd_multi_process` looks up the owning easy handle by `mid`, matches the request by `resolv_id`, stores A vs AAAA results in the right slot, decrements `queries_ongoing`, marks the easy as dirty, and drops orphaned results if the transfer disappeared. `Curl_async_take_result` performs optional HTTPS RR c-ares progress, returns `CURLE_AGAIN` until `async->done`, then assembles a `Curl_dns_entry`, transfers optional HTTPS RR info, and finally shuts down the threaded async context.

## Dependencies
- Depends on curl's thread queue infrastructure (`thrdqueue.h`, `curl_threads.h`).
- Uses standard resolver APIs via `getaddrinfo` or curl's IPv4 fallback shim.
- Optionally uses c-ares for HTTPS RR when both `USE_ARES` and `USE_HTTPSRR` are available.
- Tied to the multi handle because the resolver queue lives on `Curl_multi`.

## Integration Points
- Implements the same `asyn.h` backend contract as the c-ares resolver, so higher layers receive uniform `Curl_dns_entry` objects.
- Shares c-ares pollset helpers from `asyn-base.c` for the HTTPS RR side channel.
- Exposes multi-handle lifecycle functions to create, tune, and destroy the shared resolver thread pool.

## Risks
- Result routing depends on `mid` plus `resolv_id`; stale or recycled handles would misroute results if those identifiers were not stable.
- If a transfer is destroyed while items are queued, cleanup must clear them from `resolv_thrdq` or leak late completions into dead ownership.
- The worker queue introduces timing-sensitive behavior around wakeups, especially when `ENABLE_WAKEUP` is absent and the code falls back to timed stutter polling.
- The HTTPS RR helper currently formats non-443 names as `_%d_.https.%s`, which is a detail worth verifying against intended naming because it differs from the c-ares backend's string.

## Test/Build Signals
- Debug env vars like `CURL_DBG_RESOLV_DELAY`, `CURL_DBG_RESOLV_FAIL_DELAY`, and `CURL_DBG_RESOLV_MAX_THREADS` are explicit test hooks for scheduler and timeout behavior.
- Verbose tracing of queue contents and resolved addresses indicates the backend is expected to be diagnosable under concurrency stress.
- Separate init/destroy APIs on `Curl_multi` show thread-pool lifetime is part of build/runtime correctness, not a hidden global.
