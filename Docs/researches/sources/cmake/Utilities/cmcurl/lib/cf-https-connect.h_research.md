# Research: sources/cmake/Utilities/cmcurl/lib/cf-https-connect.h

## Purpose
Declares the public interface for the HTTPS-specific setup filter implemented in `cf-https-connect.c`. It gives the rest of the connection stack a way to register the `HTTPS-CONNECT` cfilter and to trigger HTTPS setup insertion for a connection.

## Important APIs/Data Structures
- `extern struct Curl_cftype Curl_cft_http_connect;` exposes the filter type object so other code can identify or instantiate the filter implementation.
- `CURLcode Curl_cf_https_setup(struct Curl_easy *data, struct connectdata *conn, int sockindex);` is the public helper used by generic connection setup to install HTTPS-specific behavior.
- Forward declarations for `Curl_cfilter`, `Curl_easy`, `connectdata`, and `Curl_cftype` keep dependencies light at the header boundary.

## Control Flow
- The header itself contains no executable logic.
- Its intended control flow is indirect: `connect.c` includes this header and calls `Curl_cf_https_setup()` during `Curl_conn_setup()` when the scheme is HTTPS.
- Consumers may also reference `Curl_cft_http_connect` for filter-type identity or creation paths.

## Dependencies
- Includes `curl_setup.h` for foundational build definitions and feature macros.
- Uses opaque declarations instead of full struct definitions, so implementation details stay in `.c` files.
- Availability is gated by `#ifndef CURL_DISABLE_HTTP`, matching the implementation file.

## Integration Points
- Imported by generic connection setup code in `connect.c`.
- Couples HTTPS scheme handling to the cfilter framework without forcing higher layers to know about baller state or ALPN selection internals.
- The exposed symbols are the contract boundary between HTTPS policy code and the generic connection-filter stack.

## Risks
- The include guard name `HEADER_CURL_CF_HTTP_H` is broader than the filename and could be confusing during maintenance.
- Because the header exports only opaque declarations, callers must obey the setup contract and not assume any internal state layout.
- If `CURL_DISABLE_HTTP` and caller expectations diverge, symbols disappear at compile time rather than failing more explicitly.

## Test/Build Signals
- Build signal is primarily feature gating: this API exists only when HTTP is compiled in.
- The small surface area lowers direct test complexity; validation is mainly through integration builds that exercise `Curl_conn_setup()` for HTTPS connections.
