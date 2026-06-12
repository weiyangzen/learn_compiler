# Research: sources/cmake/Utilities/cmcurl/lib/http_negotiate.h

## Purpose
`http_negotiate.h` declares the internal HTTP `Negotiate`/SPNEGO auth entry points.

## Important APIs/Data Structures
- `Curl_input_negotiate(struct Curl_easy *data, struct connectdata *conn, bool proxy, const char *header)`: parses an incoming Negotiate challenge.
- `Curl_output_negotiate(struct Curl_easy *data, struct connectdata *conn, bool proxy)`: creates the next outgoing Negotiate authorization header.

## Control Flow
- The header captures a two-phase auth workflow: challenge ingestion and response generation.
- Both APIs take an explicit `struct connectdata *conn`, which signals that Negotiate state is connection-bound rather than purely request-bound.

## Dependencies
- Requires `curl_setup.h`.
- Exposed only when HTTP is enabled and `USE_SPNEGO` is configured.

## Integration Points
- Used by the HTTP auth negotiation machinery to handle `WWW-Authenticate: Negotiate` and `Proxy-Authenticate: Negotiate`.
- The explicit connection parameter ties this API into connection reuse/auth caching behavior.

## Risks
- Callers need to preserve correct per-connection sequencing across reused connections; the header itself offers no guardrails beyond the function signatures.

## Test/Build Signals
- Hidden entirely when `USE_SPNEGO` is not enabled.
- Successful builds require backend auth support and the implementation in `http_negotiate.c`.
