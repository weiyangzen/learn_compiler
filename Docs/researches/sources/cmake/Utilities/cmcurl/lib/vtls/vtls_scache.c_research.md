# Research: sources/cmake/Utilities/cmcurl/lib/vtls/vtls_scache.c

## Purpose
Implements the generic TLS session cache used by vtls backends. It stores sessions per peer/configuration key, manages cache eviction and expiration, supports shared-cache locking, associates arbitrary backend-owned objects with a peer, and optionally imports/exports session tickets.

## Important APIs/data structures
- `struct Curl_ssl_scache_peer`: cache slot keyed by peer/configuration, with optional client-auth identity, linked-list of sessions, optional backend-owned object, HMAC metadata for export/import, max-session count, recency age, and exportability flags.
- `struct Curl_ssl_scache`: top-level cache object with peer array, lifetime defaults, global age counter, and lock-state tracking.
- `Curl_ssl_peer_key_make()`: builds the cache key from hostname, port, transport, verification flags, TLS version/options, cipher/curve settings, CA material, pinned key, client cert, and backend implementation ID.
- `Curl_ssl_session_create()`, `Curl_ssl_session_create2()`, `Curl_ssl_session_destroy()`: ownership helpers for cached session objects.
- Cache lifecycle APIs: `Curl_ssl_scache_create()`, `Curl_ssl_scache_destroy()`, `Curl_ssl_scache_use()`, `Curl_ssl_scache_lock()`, `Curl_ssl_scache_unlock()`.
- Session/object operations: `Curl_ssl_scache_put()`, `Curl_ssl_scache_return()`, `Curl_ssl_scache_take()`, `Curl_ssl_scache_add_obj()`, `Curl_ssl_scache_get_obj()`, `Curl_ssl_scache_remove_all()`.
- Optional export/import path under `USE_SSLS_EXPORT`: `Curl_ssl_session_import()` and `Curl_ssl_session_export()`.

## Control flow
- Peer keys are generated from both endpoint identity and the TLS configuration that influences session validity. Relative-path CA inputs mark keys as local (`:L`) while globally reusable keys end with `:G`.
- The cache object is discovered from either `data->share->ssl_scache` or `data->multi->ssl_scache`, with share-owned caches taking precedence.
- On session insertion, `cf_scache_add_session()` clamps validity to backend-independent maximum lifetimes, discards already expired sessions, creates or finds a matching peer slot, and appends the session while enforcing peer-specific limits.
- TLS 1.3 sessions are handled specially: expired or non-1.3 entries are removed and multiple sessions per peer may be kept; non-1.3 sessions replace prior entries.
- Session retrieval removes expired entries first, then takes the head of the peer’s session list and bumps recency age for replacement heuristics.
- Backend-owned objects, such as Schannel credential handles, are cached per peer via `Curl_ssl_scache_add_obj()` and destroyed via registered destructors when replaced or evicted.
- Export support computes an HMAC over peer keys so sessions can be serialized without always exposing the original peer key; import can match either explicit peer keys or salt+HMAC pairs.

## Dependencies
- Generic vtls configuration access through `vtls/vtls.h`, `vtls/vtls_int.h`, and session packing helpers from `vtls/vtls_spack.h`.
- Curl linked-list, dynamic buffer, share locking, tracing, SHA-256, and random/HMAC helpers.
- Connection and easy-handle state from `urldata.h` and `cfilters.h`.

## Integration points
- Backends call `Curl_ssl_scache_put()` / `take()` for resumable sessions and `add_obj()` / `get_obj()` for backend-native reusable state.
- `vtls.c` uses the peer key generation and session reuse helpers to connect connection identity/configuration with backend resumption behavior.
- Schannel specifically reuses this cache to store `Curl_schannel_cred` objects and to gate reuse by client-certificate/auth settings.
- Share handles can make this cache process-global across multiple easy handles, so locking integrates with curl’s share API.

## Risks
- Cache keys are intentionally broad; omitting a TLS-relevant parameter would allow unsafe cross-configuration session reuse.
- Relative-path CA or issuer settings make keys local-only; incorrect path normalization could over- or under-share sessions between processes.
- Manual age-based peer replacement is simple and global; hot peers can evict cold but still-valid entries unexpectedly.
- Export/import support mixes cryptographic matching with cache slot recovery; mistakes here could attach sessions to the wrong peer.
- Object caching shares ownership across backends and the cache; destructor misuse can leak or prematurely free native backend resources.

## Test/build signals
- The file has a clear split between always-on session caching and `USE_SSLS_EXPORT` functionality, so build coverage should include both modes when available.
- Trace messages around peer lookup, session add/take, import, and export provide useful runtime assertions for session-reuse tests.
- The explicit max lifetime constants, expiration pruning, and TLS 1.3 special handling are strong targets for unit or integration tests around resumption policy.
