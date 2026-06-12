# Research: sources/cmake/Utilities/cmcurl/lib/http_proxy.c

## Purpose
`http_proxy.c` implements the HTTP proxy connection filter and helper routines for building CONNECT requests. It decides how proxy headers are assembled, chooses the correct subfilter after ALPN negotiation, and exposes proxy-specific query hooks to the rest of the connection stack.

## Important APIs/Data Structures
- `dynhds_add_custom()`: collects caller-supplied headers and decides which ones should propagate to server, proxy, or CONNECT requests.
- `Curl_http_proxy_get_destination()`: resolves the effective target host/port, respecting `conn_to_host`, `conn_to_port`, and secondary-socket routing.
- `struct cf_proxy_ctx`: per-filter state storing the CONNECT HTTP version and whether a protocol-specific subfilter has already been installed.
- `Curl_http_proxy_create_CONNECT()`: builds an internal `httpreq` for a proxy CONNECT tunnel, including auth, Host, User-Agent, Proxy-Connection, and custom proxy headers.
- `Curl_cf_http_proxy_query()`: answers proxy-specific connection-filter queries.
- `Curl_cf_http_proxy_insert_after()`: allocates and inserts the HTTP proxy filter.
- `Curl_cft_http_proxy`: the exported filter type.

## Control Flow
- `dynhds_add_custom()` first determines whether the current request is going directly to the server, to a forward proxy, or is a CONNECT tunnel setup. It then walks one or two header lists depending on `sep_headers`.
- While copying custom headers it applies several suppression rules: skip duplicate `Host`, defer `Content-Type` for form/mime posts, suppress caller `Content-Length` during auth negotiation, ban `Transfer-Encoding` for HTTP/2+, and block forwarding sensitive `Authorization`/`Cookie` headers to disallowed hosts.
- `Curl_http_proxy_create_CONNECT()` resolves the tunnel authority string, creates a `CONNECT` request object, asks the auth layer to populate proxy auth state, then conditionally adds standard headers and caller-provided proxy headers.
- The filter's `do_connect` implementation `http_proxy_cf_connect()` first connects the next filter, then inspects negotiated ALPN and installs an HTTP/1.0, HTTP/1.1, or HTTP/2 proxy subfilter exactly once. After insertion it restarts the connect process through the new subchain.
- Once a subfilter is installed and connected, the outer proxy filter marks itself connected and future connect calls complete immediately.
- `Curl_cf_http_proxy_query()` handles `CF_QUERY_HOST_PORT` and intentionally reports no negotiated ALPN for the proxy filter itself, delegating other queries downward.

## Dependencies
- Requires HTTP and proxy support.
- Depends on internal HTTP request building (`http.h`), connection filters (`cfilters.h`), proxy-specific subfilters (`cf-h1-proxy.h`, `cf-h2-proxy.h`), auth helpers, URL/connection state, tracing, and string parsing.

## Integration Points
- Sits in the connection-filter chain as `Curl_cft_http_proxy`.
- Calls into the generic HTTP auth layer via `Curl_http_output_auth()` to populate proxy authorization headers.
- Chooses and inserts protocol-specific CONNECT implementations based on ALPN, making it a bridge between generic proxy handling and concrete HTTP/1 or HTTP/2 proxy transports.

## Risks
- Header propagation rules are subtle and security-sensitive, especially around `Authorization` and `Cookie` forwarding.
- CONNECT behavior depends on negotiated ALPN; unsupported ALPN values are fatal, so interoperability can break when a proxy negotiates an unexpected protocol token.
- The connect method intentionally restarts itself after subfilter insertion, which is clean but makes sequencing bugs in filter-chain setup particularly costly.

## Test/Build Signals
- Compiled only when neither HTTP nor proxy support is disabled.
- Good validation signals include correct CONNECT request generation, separated proxy vs server custom headers, ALPN-driven subfilter selection, and correct query behavior for host/port reporting.
