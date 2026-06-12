# Research: sources/cmake/Utilities/cmcurl/lib/socks_gssapi.c

## Purpose
Implements the Unix/GSSAPI variant of SOCKS5 GSS-API authentication and protection negotiation for proxy connections.

## Important APIs/Data Structures
- `check_gss_err()` converts GSS major/minor status codes into curl log output using `gss_display_status`.
- `Curl_SOCKS5_gssapi_negotiate()` performs the complete SOCKS5 GSS-API handshake, security-context establishment, username introspection, and protection-level negotiation.
- Uses standard GSS types such as `gss_ctx_id_t`, `gss_buffer_desc`, and `gss_name_t`.

## Control Flow
- Builds a service principal from `STRING_PROXY_SERVICE_NAME` or the proxy host.
- Temporarily forces the proxy socket into blocking mode.
- Repeatedly calls `Curl_gss_init_sec_context()` and exchanges SOCKS subnegotiation tokens until the context is established.
- Queries and logs the authenticated client name, then negotiates protection level using either the legacy NEC cleartext variant or wrapped `gss_wrap`/`gss_unwrap` tokens.
- Restores nonblocking mode and stores the negotiated encryption type on the connection.

## Dependencies
- Compiles only with `HAVE_GSSAPI` and proxy support enabled.
- Depends on `curl_gssapi.h`, `connect.h`, `cfilters.h`, `curlx/nonblock.h`, and `socks.h`.
- Uses the blocking helper `Curl_blockread_all()` from `socks.c`.

## Integration Points
- Called from the SOCKS5 state machine in `socks.c` when the server selects GSS-API authentication.
- Updates `conn->socks5_gssapi_enctype`, which later influences SOCKS5 behavior.
- Emits detailed failures through curl's logging and returns `CURLE_COULDNT_CONNECT` or `CURLE_OUT_OF_MEMORY` on negotiation failures.

## Risks
- This code intentionally switches to blocking I/O, so it can stall the connect path if the proxy or network misbehaves.
- The protection-level branch documents RFC-1961 compatibility concerns around NEC behavior, which is a subtle interoperability hazard.
- If confidentiality or integrity protection is negotiated, later curl data-path support is limited elsewhere, so successful auth can still lead to unsupported-operation failure.

## Test/Build Signals
- Build guard is `#if defined(HAVE_GSSAPI) && !defined(CURL_DISABLE_PROXY)`.
- Apple-specific diagnostic suppression hints that deprecated GSS symbols may be in use on macOS.
- No explicit unit-test markers are present.
