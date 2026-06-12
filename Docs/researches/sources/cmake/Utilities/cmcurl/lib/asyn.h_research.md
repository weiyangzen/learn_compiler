# Research: sources/cmake/Utilities/cmcurl/lib/asyn.h

## Purpose
This header defines curl's internal asynchronous resolver abstraction, including the common `Curl_resolv_async` object and the backend API that c-ares and threaded resolution implementations must satisfy.

## Important APIs/Data Structures
- `struct Curl_resolv_async` stores per-request resolver state: backend-specific context, timing, DNS query bitmasks, transport, hostname, and lifecycle flags.
- Backend entry points include global init/cleanup, `Curl_async_getaddrinfo`, `Curl_async_take_result`, `Curl_async_pollset`, `Curl_async_await`, and result-inspection helpers.
- Backend-specific context structs are `struct async_ares_ctx` and `struct async_thrdd_ctx`.
- The header also exposes threaded-multi lifecycle APIs and shared c-ares helper prototypes.

## Control Flow
The header documents the expected resolver lifecycle: global init at `curl_global_init`, per-request async start via `Curl_async_getaddrinfo`, repeated polling through `Curl_async_pollset` and `Curl_async_take_result`, optional blocking fallback with `Curl_async_await`, and cleanup through shutdown/destroy helpers. When async resolution is not compiled in, most APIs become macros returning fixed results so callers can still build uniformly.

## Dependencies
- Includes `curl_setup.h` and conditionally `httpsrr.h` and `ares.h`.
- Forward-declares `Curl_easy`, `Curl_multi`, `Curl_dns_entry`, `easy_pollset`, and resolver-specific types.

## Integration Points
- Every async resolver backend is shaped around this contract.
- `Curl_resolv_async` is the handoff object between connection/DNS filters and the chosen backend implementation.
- The `USE_CURL_ASYNC` macro unifies builds that have either async resolution or DoH, which lets higher layers reason about "async-capable" resolution generically.

## Risks
- The header carries substantial feature-matrix complexity; mismatched preprocessor combinations can silently change struct layout or API availability.
- `hostname[1]` makes `Curl_resolv_async` a flexible-array-like allocation pattern, so all creators must size allocations correctly.
- Macro stubs in non-async builds can hide misuse if callers assume richer behavior than the fallback contract provides.

## Test/Build Signals
- The `#error` forbidding simultaneous `USE_RESOLV_ARES` and `USE_RESOLV_THREADED` is a strong build invariant.
- Explicit comments about `Curl_async_await()` hanging the multi interface show this path exists mainly for controlled fallback/testing, not the normal nonblocking flow.
