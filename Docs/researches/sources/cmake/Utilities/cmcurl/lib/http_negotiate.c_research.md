# Research: sources/cmake/Utilities/cmcurl/lib/http_negotiate.c

## Purpose
`http_negotiate.c` implements HTTP `Negotiate`/SPNEGO authentication handling, including challenge parsing, security-context setup, token generation, and per-connection state transitions for both server and proxy authentication.

## Important APIs/Data Structures
- `Curl_input_negotiate()`: consumes a `Negotiate` challenge header, resolves user/service/host inputs, optionally gathers channel-binding data, and decodes the incoming SPNEGO token into the connection's `negotiatedata`.
- `Curl_output_negotiate()`: emits the next `Authorization: Negotiate ...` or `Proxy-Authorization: Negotiate ...` header and advances auth state.
- Internal helper `http_auth_nego_reset()` resets the per-connection auth state and frees SPNEGO context material.
- Core external state comes from `conn->http_negotiate_state`, `conn->proxy_negotiate_state`, `struct negotiatedata`, and `struct auth`.

## Control Flow
- `Curl_input_negotiate()` chooses host or proxy credentials, service name, hostname, state enum, and target `negotiatedata` based on the `proxy` flag.
- It extracts any input token following the `Negotiate` scheme, records whether challenge data is present, and handles restart/rejection cases:
  - empty token after prior success restarts auth,
  - empty token after an in-progress exchange is treated as login denial.
- When supported, the function populates SSL channel binding data so SPNEGO can bind the auth exchange to the TLS session.
- It then calls `Curl_auth_decode_spnego_message()`. Any failure resets the connection auth state and context.
- `Curl_output_negotiate()` checks persistence behavior, ensures a context exists by calling `Curl_input_negotiate(..., "Negotiate")` if needed, generates an output token with `Curl_auth_create_spnego_message()`, formats the header, and stores it into the request state.
- State transitions move through `GSS_AUTHSENT`, `GSS_AUTHDONE`, and `GSS_AUTHSUCC` depending on backend status values. Once done, future requests suppress further auth headers by setting `authp->done = TRUE`.

## Dependencies
- Requires HTTP plus `USE_SPNEGO`.
- Depends on internal connection-filter state, tracing, TLS channel-binding support, auth helpers from `vauth/vauth.h`, and string parsing.
- Has feature-specific branches for GSSAPI and Windows SSPI behavior.

## Integration Points
- Part of the broader HTTP auth engine: challenge headers feed into `Curl_input_negotiate()`, and outgoing request assembly consumes `data->req.userpwd` or `proxyuserpwd` set by `Curl_output_negotiate()`.
- Tied to TLS through optional channel binding and to per-connection auth caching through `Curl_auth_nego_get()`.

## Risks
- Stateful multi-round auth is easy to desynchronize; this file explicitly handles restart and nonpersistent-auth cases, which are failure-prone paths.
- Channel binding introduces TLS-dependent failure modes that only appear on secure connections and only with supporting auth backends.
- The code deliberately falls back to unauthenticated continuation on one specific `CURLE_AUTH_ERROR` path for compatibility, which can hide backend issues.

## Test/Build Signals
- Compiled only when HTTP is enabled and `USE_SPNEGO` is present.
- Good validation signals include proxy vs origin auth behavior, restart on repeated empty challenges, channel-binding retrieval under TLS, and header suppression once the connection is authenticated.
