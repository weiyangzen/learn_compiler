# Research: sources/cmake/Utilities/cmcurl/lib/vtls/vtls_int.h

## Purpose
Defines internal vtls types and contracts that concrete TLS backends must satisfy. It captures ALPN buffer formats, TLS connection state enums, the per-filter `ssl_connect_data` layout, and the `struct Curl_ssl` backend vtable consumed by `vtls.c`.

## Important APIs/data structures
- ALPN constants for `http/1.0`, `http/1.1`, `h2`, and `h3`, plus `ALPN_NAME_MAX`, `ALPN_ENTRIES_MAX`, and `ALPN_PROTO_BUF_MAX`.
- `struct alpn_spec` and `struct alpn_proto_buf`: generic representations of desired protocols and wire/text encodings.
- Connection state enums:
  - `ssl_connect_state`: stepwise handshake phases.
  - `ssl_connection_state`: none, deferred, negotiating, complete.
  - `ssl_earlydata_state`: early-data lifecycle.
- `struct ssl_connect_data`: per-filter state containing backend vtable pointer, peer identity, ALPN choice, backend-private memory, call context, handshake completion time, negotiated ALPN string, early-data queue/limits, state enums, IO-need flags, and status bits.
- `struct Curl_ssl`: the backend vtable, including init/cleanup/version, shutdown, data pending, randomness, handshake, pollset adjustment, internals access, close, engine hooks, SHA-256 support, plain send/recv, and channel-binding hooks.
- Internal helpers declared for generic use: `Curl_ssl_adjust_pollset()`, `Curl_ssl_cf_is_proxy()`, and `Curl_on_session_reuse()`.

## Control flow
- `vtls.c` allocates `struct ssl_connect_data`, filling `backend` with zeroed storage sized by `Curl_ssl.sizeof_ssl_backend_data`.
- During connection setup and data transfer, `vtls.c` drives state transitions using the enums defined here and delegates concrete operations through the `struct Curl_ssl` callbacks.
- ALPN helpers declared here are implemented in `vtls.c` and reused by backend code such as Schannel during handshake setup and completion.

## Dependencies
- `cfilters.h`, `select.h`, `urldata.h`, and `vtls/vtls.h` for filter integration, pollset definitions, easy-handle state, and shared TLS declarations.

## Integration points
- Every TLS backend implements a `const struct Curl_ssl` object matching this vtable shape.
- The Schannel backend advertises `sizeof(struct schannel_ssl_backend_data)` through this contract so generic vtls allocation can reserve per-backend state.
- Higher-level connection filter behavior in `vtls.c` relies on the exact semantics documented implicitly by these callback fields.

## Risks
- This vtable is the critical ABI between generic vtls logic and backend implementations; reordering or changing semantics can break all backends.
- `sizeof_ssl_backend_data` must stay consistent with the backend’s private struct or memory corruption follows.
- State fields in `ssl_connect_data` are shared between generic code and backends; invalid transitions can break shutdown, polling, ALPN, or early-data flows.

## Test/build signals
- A backend failing to implement required callbacks or mismatching function signatures will usually surface at compile time.
- The rich state and callback surface implies integration tests should cover handshake progression, pollset adjustments, shutdown, session reuse, ALPN negotiation, and plain send/recv delegation.
