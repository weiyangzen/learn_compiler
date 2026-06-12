# Research: sources/cmake/Utilities/cmcurl/lib/vtls/wolfssl.h

## Purpose
This header defines the public interface for curl's wolfSSL backend. It exposes the backend vtable, the per-connection backend context structure, and helper callbacks used by vtls-layer code that orchestrates wolfSSL connections.

## Important APIs/data structures
`struct wssl_ctx` is the central state holder. It contains:

- `ssl_ctx` for the wolfSSL context
- `ssl` for the live connection handle
- `io_result` and `hs_result` for deferred error propagation
- `io_send_blocked_len` for shutdown/send retry handling
- `x509_store_setup` and `shutting_down` state bits

The header exports `Curl_ssl_wolfssl`, which is the backend registration object consumed by the generic vtls layer.

It also declares:

- `Curl_wssl_version`
- `Curl_wssl_ctx_init`
- `Curl_wssl_need_httpsrr`
- `Curl_wssl_setup_x509_store`
- `Curl_wssl_cache_session` when `HAVE_EX_DATA`
- `Curl_wssl_verify_pinned`
- `Curl_wssl_report_handshake`

Two callback typedefs shape extension points:

- `Curl_wssl_ctx_setup_cb` for pre-handle setup on the `WOLFSSL_CTX`
- `Curl_wssl_init_session_reuse_cb` for customizing session-reuse and early-data decisions

## Control flow
The header describes a backend lifecycle where a caller:

1. Allocates/owns a `struct wssl_ctx` as backend storage.
2. Calls `Curl_wssl_ctx_init` to create the wolfSSL context and handle, configure ALPN/session reuse, and install application hooks.
3. Optionally calls `Curl_wssl_setup_x509_store` before or during handshake if certificate store setup must be forced.
4. Uses `Curl_wssl_verify_pinned` after handshake if pinned-key verification is configured.
5. Uses `Curl_wssl_report_handshake` for final human-readable connection reporting.

The header itself contains no state machine, but the declared callbacks show where higher-level code can influence initialization and resumption.

## Dependencies
This interface exists only under `USE_WOLFSSL`.

It depends on:

- `curl_setup.h`
- `urldata.h`
- wolfSSL configuration headers via `<wolfssl/options.h>`

It forward-declares ALPN/session/cache/peer types from curl and core wolfSSL opaque types such as `WOLFSSL`, `WOLFSSL_CTX`, and `WOLFSSL_SESSION`.

## Integration points
The intended consumers are curl's internal vtls orchestration code and the implementation in `wolfssl.c`. Session reuse hooks tie the backend to `vtls_scache.h`, while pinned verification ties it to ASN.1 certificate parsing helpers.

The `Curl_ssl_wolfssl` symbol is the main integration point for backend registration.

## Risks
This header exposes low-level callback contracts that depend on correct ownership and ordering. A caller invoking `Curl_wssl_ctx_init` with invalid ALPN/session callback behavior could create subtle handshake or early-data bugs.

Because the header only exists when `USE_WOLFSSL` is defined, any unconditional references outside guarded code would break non-wolfSSL builds.

The state bits in `struct wssl_ctx` are small but semantically important. Mismanaging `x509_store_setup` or `shutting_down` would alter handshake and shutdown behavior in ways not obvious from the type alone.

## Test/build signals
The file is build-gated by `USE_WOLFSSL`, and `Curl_wssl_cache_session` is additionally gated by `HAVE_EX_DATA`.

There are no tests or runtime logic here; validation is through compile-time consistency with `wolfssl.c` and the vtls call sites that consume these declarations.
