# Research: sources/cmake/Utilities/cmcurl/lib/http_digest.h

## Purpose
`http_digest.h` declares the internal HTTP Digest authentication hooks used by the HTTP layer.

## Important APIs/Data Structures
- `Curl_input_digest(struct Curl_easy *data, bool proxy, const char *header)`: challenge parser.
- `Curl_output_digest(struct Curl_easy *data, bool proxy, const unsigned char *request, const unsigned char *uripath)`: authorization header generator.
- `Curl_http_auth_cleanup_digest(struct Curl_easy *data)`: state cleanup for both host and proxy digest caches.

## Control Flow
- The API is arranged around the normal auth lifecycle: parse challenge -> generate next request header -> clean up when the transfer/auth cache is torn down.
- The `proxy` boolean is the key control input that selects whether each call works against origin-server or proxy auth state.

## Dependencies
- Requires `curl_setup.h`.
- The declarations assume access to internal `Curl_easy` request/auth state and to the Digest support routines provided by the auth subsystem.

## Integration Points
- Included by HTTP auth orchestration code that reacts to `WWW-Authenticate` and `Proxy-Authenticate` headers.
- The output function is designed to mutate request header state rather than return a standalone auth token.

## Risks
- Because the interface is small and stateful, misuse is mostly about calling order: generating output before a challenge exists or forgetting cleanup can lead to stale auth state.

## Test/Build Signals
- Available only when neither `CURL_DISABLE_HTTP` nor `CURL_DISABLE_DIGEST_AUTH` is defined.
- Linkage should resolve directly to `http_digest.c`; no fallback stubs are provided in this header.
