# Research: sources/cmake/Utilities/cmcurl/lib/vtls/vtls_scache.h

## Purpose
This header defines curl's TLS session cache interface and the shared session record layout used by TLS backends. It is the contract layer between a backend such as wolfSSL and the cache implementation that stores resumable sessions, per-peer auxiliary TLS objects, and optional export/import support.

## Important APIs/data structures
`struct Curl_ssl_session` is the key data structure. It stores serialized session bytes, expiry time, negotiated TLS protocol ID, ALPN, 0-RTT limit, optional QUIC transport parameters, and a list node used by the cache implementation.

`Curl_ssl_scache_create` and `Curl_ssl_scache_destroy` manage the cache instance lifetime.

`Curl_ssl_peer_key_make` derives a cache key from peer identity plus TLS configuration, including proxy-specific handling when the filter is a TLS proxy filter.

`Curl_ssl_scache_use`, `Curl_ssl_scache_lock`, `Curl_ssl_scache_unlock`, `Curl_ssl_scache_get_obj`, and `Curl_ssl_scache_add_obj` expose low-level cache/object access. The object APIs are generic and accept backend-specific destructors.

`Curl_ssl_session_create`, `Curl_ssl_session_create2`, and `Curl_ssl_session_destroy` manage detached session records before they are inserted into the cache.

`Curl_ssl_scache_put`, `Curl_ssl_scache_take`, `Curl_ssl_scache_return`, and `Curl_ssl_scache_remove_all` are the high-level session lifecycle operations a TLS backend is expected to use.

When `USE_SSLS_EXPORT` is enabled, `Curl_ssl_session_import` and `Curl_ssl_session_export` add persistence hooks for exporting/importing sessions across process boundaries.

## Control flow
The intended flow is:

1. A TLS backend decides whether caching is enabled through `Curl_ssl_scache_use`.
2. It generates a peer/TLS cache key with `Curl_ssl_peer_key_make`.
3. On connect, it calls `Curl_ssl_scache_take` to obtain a candidate reusable session.
4. After handshake, it either returns the session with `Curl_ssl_scache_return` or inserts a newly serialized session with `Curl_ssl_scache_put`.
5. For backend-specific shared objects, callers explicitly lock the cache, inspect or replace entries with `Curl_ssl_scache_get_obj` or `Curl_ssl_scache_add_obj`, then unlock promptly.

The header also encodes policy hints: TLS 1.3 sessions are capped at one week, older protocol sessions at one day.

## Dependencies
The header depends on `curl_setup.h`, `cfilters.h`, and `urldata.h`, and it forward-declares `Curl_cfilter`, `Curl_easy`, `Curl_ssl_scache`, `Curl_ssl_session`, and `ssl_peer`.

It uses curl core types such as `CURLcode`, `curl_off_t`, `struct Curl_llist_node`, and callback types like `curl_ssls_export_cb`.

## Integration points
TLS backends integrate here to share resumption tickets and peer-specific TLS state. In this subset, `wolfssl.c` clearly consumes this contract through `Curl_ssl_scache_use`, `Curl_ssl_scache_take`, `Curl_ssl_scache_put`, and `Curl_ssl_scache_return`.

`vtls_spack.c` complements this header by serializing and deserializing `struct Curl_ssl_session` when session export is enabled.

The import/export hooks imply integration with higher-level easy/multi session state and any caller that wants resumable sessions outside the live cache lifetime.

## Risks
Ownership rules are strict and easy to misuse. Several APIs take ownership regardless of success, and object-sharing callers are responsible for refcount discipline under the cache lock.

The cache key must include backend/version identity correctly. If `tls_id` is too coarse, incompatible session bytes could be reused across backend or protocol revisions.

The generic object cache API is powerful but weakly typed. A destructor mismatch or stale pointer reuse would become a backend-specific memory safety bug.

Expiry handling is policy-driven in the interface, but actual enforcement is elsewhere. Callers can still reinsert sessions that are technically stale if backend logic is wrong.

## Test/build signals
The whole header is gated by `USE_SSL`; export/import hooks are additionally gated by `USE_SSLS_EXPORT`.

There is no implementation or test logic in this file. Validation signals are interface-level: compile success depends on matching declarations and correct type visibility in TLS backend code.
