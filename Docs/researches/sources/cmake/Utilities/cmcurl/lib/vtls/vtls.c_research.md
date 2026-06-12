# Research: sources/cmake/Utilities/cmcurl/lib/vtls/vtls.c

## Purpose
Implements the generic TLS abstraction layer used by libcurl/cmcurl internals. This file centralizes backend selection, SSL config cloning/matching, TLS connection-filter lifecycle management, ALPN handling, pinned-public-key checks, certificate info accumulation, early-data orchestration, and generic dispatch into the active backend.

## Important APIs/data structures
- Global backend pointer `const struct Curl_ssl *Curl_ssl` and the optional multi-backend proxy `Curl_ssl_multi`.
- SSL config helpers: `Curl_ssl_easy_config_init()`, `Curl_ssl_easy_config_complete()`, `Curl_ssl_conn_config_init()`, `Curl_ssl_conn_config_cleanup()`, `Curl_ssl_conn_config_match()`, `Curl_ssl_conn_config_update()`.
- `struct ssl_connect_data`: allocated per TLS filter and defined in `vtls_int.h`; this file initializes, drives, and frees it.
- TLS filter lifecycle: `ssl_cf_connect()`, `ssl_cf_send()`, `ssl_cf_recv()`, `ssl_cf_shutdown()`, `ssl_cf_adjust_pollset()`, `ssl_cf_query()`, `ssl_cf_cntrl()`, `ssl_cf_destroy()`, `ssl_cf_close()`.
- Filter types `Curl_cft_ssl` and `Curl_cft_ssl_proxy`, plus insertion helpers `Curl_ssl_cfilter_add()`, `Curl_cf_ssl_insert_after()`, `Curl_cf_ssl_proxy_insert_after()`, `Curl_ssl_cfilter_remove()`.
- ALPN utilities: `Curl_alpn_to_proto_buf()`, `Curl_alpn_to_proto_str()`, `Curl_alpn_contains_proto()`, `Curl_alpn_restrict_to()`, `Curl_alpn_copy()`, `Curl_alpn_set_negotiated()`.
- Session-reuse helper `Curl_on_session_reuse()` for early-data and ALPN consistency handling.
- Generic security helpers: `Curl_ssl_random()`, `Curl_pin_peer_pubkey()`, `Curl_ssl_init_certinfo()`, `Curl_ssl_push_certinfo_len()`, `Curl_ssl_get_channel_binding()`.

## Control flow
- Startup configuration is split between handle initialization (`Curl_ssl_easy_config_init`) and late completion (`Curl_ssl_easy_config_complete`), where default CA settings are populated and easy-handle string/blob options are projected into primary TLS config structs.
- When a connection is created, `Curl_ssl_conn_config_init()` clones the easy-handle primary config into connection-owned memory so cached/reused connections outlive the handle that created them.
- `ssl_cf_connect()` ensures the lower transport filter is connected first, validates TLS preference consistency once, initializes peer identity/SNI/session-cache key data, and then delegates to the backend’s `do_connect`.
- Once connected, `ssl_cf_send()` and `ssl_cf_recv()` route application data through the backend while also handling deferred TLS early-data handshakes.
- `ssl_cf_shutdown()` and `Curl_ssl_cfilter_remove()` coordinate orderly backend shutdown with bounded blocking and socket polling.
- Multi-SSL builds use `Curl_ssl_multi` and `multissl_setup()` to select a concrete backend from environment variables, compile-time defaults, or the first available implementation.
- `Curl_pin_peer_pubkey()` performs backend-independent pinned-key matching against either `sha256//...` pins or DER/PEM files.
- ALPN helpers convert desired protocols to wire format, record negotiated protocol strings, and reject resumed sessions whose ALPN confirmation does not match expectations.

## Dependencies
- Curl connection filter framework from `cfilters.h`.
- Backend contracts from `vtls/vtls.h` and `vtls/vtls_int.h`.
- Session cache integration from `vtls/vtls_scache.h`.
- Backend descriptors from backend headers such as `openssl.h`, `gtls.h`, `wolfssl.h`, `schannel.h`, `mbedtls.h`, and `rustls.h`.
- Shared utilities for strings, base64, file I/O, progress/timing, socket polling, key logging, and certificate extraction.

## Integration points
- Every concrete TLS backend plugs into this file through the `struct Curl_ssl` vtable.
- Connection filters created here become part of the transport stack for direct HTTPS and HTTPS proxy connections.
- Session cache, ALPN state, and early-data state are coordinated here across backend-specific implementations.
- Exposes backend internals and negotiated ALPN to higher layers through cfilter query hooks.
- Updates `conn->httpversion_seen` when ALPN yields HTTP/1.1, h2, or h3, tying TLS negotiation directly into higher protocol selection.

## Risks
- This file is the central abstraction boundary; contract drift between backend vtables and generic assumptions can break all TLS backends.
- Early-data/deferred-connect handling is subtle and cross-cuts connect/send/recv logic; mistakes can duplicate, skip, or misreport application bytes.
- Multi-SSL backend selection is global state. Selection timing or environment-based overrides can make startup behavior surprising.
- ALPN resume validation is intentionally strict; misconfigured session reuse can turn into connection failures instead of silent protocol fallback.
- Config cloning and matching must stay synchronized with `ssl_primary_config` fields or connection reuse decisions will become unsound.

## Test/build signals
- Supports both single-backend and `CURL_WITH_MULTI_SSL` builds, so build coverage should include both configurations.
- Runtime logs around ALPN, key logging, session reuse, early data, and shutdown provide strong signals for integration tests.
- The file contains both positive helpers and many explicit failure paths for invalid TLS version combinations, malformed pins, and unsupported backend operations, making it a good source of negative tests.
