# Research: sources/cmake/Utilities/cmcurl/lib/socks.h

## Purpose
Declares the internal SOCKS proxy helper APIs shared across the main SOCKS filter implementation and the GSSAPI/SSPI authentication backends.

## Important APIs/Data Structures
- `Curl_blockread_all()` exposes the blocking read helper used only during SOCKS GSSAPI-style handshakes.
- `Curl_SOCKS5_gssapi_negotiate()` is declared when GSSAPI or Windows SSPI support is enabled.
- `Curl_cf_socks_proxy_insert_after()` creates and inserts the SOCKS connection filter.
- `extern struct Curl_cftype Curl_cft_socks_proxy;` exports the filter type object.

## Control Flow
- No executable logic is defined here.
- The header splits responsibilities: general SOCKS filter functions are always available when proxy support is on, while GSSAPI negotiation is optional at compile time.

## Dependencies
- Requires `curl_setup.h` for common curl types.
- Existence of declarations is guarded by `CURL_DISABLE_PROXY` and, for GSSAPI negotiation, by `HAVE_GSSAPI || USE_WINDOWS_SSPI`.

## Integration Points
- Included by `socks.c`, `socks_gssapi.c`, and `socks_sspi.c`.
- Serves as the contract between the main nonblocking SOCKS state machine and the platform-specific authentication helpers.

## Risks
- The comment on `Curl_blockread_all()` explicitly notes its blocking behavior; misuse outside narrow authentication paths would violate curl's usual nonblocking design.
- Credential lifetime for `Curl_cf_socks_proxy_insert_after()` is caller-owned, not duplicated, which is easy to misuse if the caller frees strings too early.

## Test/Build Signals
- Major build gates are `CURL_DISABLE_PROXY`, `HAVE_GSSAPI`, and `USE_WINDOWS_SSPI`.
- No direct tests or inline assertions are present.
