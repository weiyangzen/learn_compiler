# Research: sources/cmake/Utilities/cmcurl/lib/url.h

## Purpose
`url.h` is the internal declaration surface for libcurl's URL/connection management layer. It exposes the main easy-handle lifecycle, connection setup, login parsing, metadata, liveness, and stream-priority helpers implemented primarily in `url.c`.

## Important APIs/data structures
- Lifecycle APIs: `Curl_open`, `Curl_close`, `Curl_init_userdefined`, and `Curl_freeset`.
- Transfer and connection APIs: `Curl_init_do`, `Curl_connect`, `Curl_conn_free`, `Curl_conn_seems_dead`, and `Curl_conn_upkeep`.
- Parsing and error mapping APIs: `Curl_parse_login_details` and `Curl_uc_to_curlcode`.
- Easy-handle metadata APIs: `Curl_meta_set`, `Curl_meta_remove`, `Curl_meta_get`, and `Curl_meta_reset`.
- Connection metadata APIs: `Curl_conn_meta_set`, `Curl_conn_meta_remove`, and `Curl_conn_meta_get`.
- Priority APIs guarded by HTTP/2 or HTTP/3 support: `Curl_data_priority_clear_state` and, with nghttp2, `Curl_data_priority_add_child`.
- `Curl_meta_dtor` defines the destructor signature used by metadata hashes.
- Macros `CURL_DEFAULT_PROXY_PORT` and `CURL_DEFAULT_HTTPS_PROXY_PORT` provide shared default ports for proxy setup.

## Control flow
This header does not implement behavior, but it defines the entry points that organize the URL layer's runtime flow. Typical use is: allocate an easy handle with `Curl_open`, initialize per-transfer state with `Curl_init_do`, establish or reuse a connection through `Curl_connect`, optionally perform upkeep or dead-connection checks during pooling, and eventually release resources through `Curl_close` or `Curl_conn_free`.

The metadata APIs define a parallel control path for attaching opaque state to easy handles or connections. Callers install a value with a destructor; later removal or object teardown triggers that destructor through the underlying hash implementation.

## Dependencies
- Includes `curl_setup.h` for core portability and type configuration.
- Uses forward-declared or externally defined internal types such as `struct Curl_easy`, `struct connectdata`, `CURLcode`, and `CURLUcode`.
- Maps closely to implementations in `url.c` and to URL parser types from the URL API layer.

## Integration points
- Included by internal modules that need to allocate easy handles, parse login strings, or interact with connection pooling behavior.
- Metadata APIs are integration hooks for subsystems that need per-handle or per-connection state without changing core structs.
- Priority helpers are integration points for HTTP/2 or HTTP/3 scheduling logic when those transports are enabled.

## Risks
- Because this header is the contract between many internal subsystems and `url.c`, signature drift or macro mismatches can create broad compile or link failures.
- The metadata APIs transfer ownership and require a destructor contract; misuse by callers can leak or prematurely free attached state.
- Build-time feature guards matter: some symbols collapse to macros such as `Curl_data_priority_clear_state(x)` or `CURLE_NOT_BUILT_IN`, so callers must tolerate configuration-dependent behavior.

## Test/build signals
- Successful compilation across feature matrices is the primary signal, since this header changes behavior mostly through declarations and feature guards.
- Link-time failures immediately reveal mismatches between this interface and `url.c`.
- Runtime validation comes indirectly from tests covering connection setup, proxy behavior, metadata cleanup, and HTTP/2 or HTTP/3 priority logic.
