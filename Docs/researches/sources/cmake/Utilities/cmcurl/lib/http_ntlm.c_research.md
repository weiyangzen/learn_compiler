# Research: sources/cmake/Utilities/cmcurl/lib/http_ntlm.c

## Purpose
`http_ntlm.c` implements the HTTP NTLM authentication handshake for origin servers and proxies. It parses incoming NTLM challenges, creates type-1 and type-3 messages, and manages per-connection NTLM handshake state.

## Important APIs/Data Structures
- `Curl_input_ntlm()`: parses `NTLM` authenticate headers and updates the connection's NTLM state machine.
- `Curl_output_ntlm()`: generates outgoing `Authorization: NTLM ...` or `Proxy-Authorization: NTLM ...` headers based on the current state.
- Uses connection-bound enums `conn->http_ntlm_state` and `conn->proxy_ntlm_state`.
- Uses `struct ntlmdata` retrieved via `Curl_auth_ntlm_get()` and generic `struct auth` completion flags.
- Temporary token data is handled with `struct bufref`, base64 helpers, and the NTLM core helper functions in `curl_ntlm_core.h`.

## Control Flow
- `Curl_input_ntlm()` first checks for the `NTLM` scheme, then selects the host or proxy state enum.
- If the header contains base64 payload after `NTLM`, it decodes that payload and passes it to `Curl_auth_decode_ntlm_type2_message()`, transitioning to `NTLMSTATE_TYPE2`.
- If no payload is present, the function interprets that based on current state:
  - after `NTLMSTATE_LAST`, it treats the exchange as restarted,
  - after `NTLMSTATE_TYPE3`, it treats the handshake as rejected and returns access denied,
  - after other in-progress states, it reports an internal handshake failure,
  - otherwise it moves to `NTLMSTATE_TYPE1` to request a new type-1 message.
- `Curl_output_ntlm()` selects request header storage, credentials, service/host names, auth state, and auth cache by `proxy`.
- It optionally initializes Windows SSPI globals, then handles state-specific output:
  - `TYPE1`: create and base64-encode a type-1 token and store it as the outgoing auth header.
  - `TYPE2`: create and encode a type-3 token in response to the parsed challenge, set the state to `TYPE3`, and mark auth done.
  - `LAST`: suppress further headers, set the picked-auth info bit, and keep auth done.
- If a request enters with `TYPE3`, the function first flips that to `LAST` so subsequent requests do not resend the final token.

## Dependencies
- Requires HTTP plus `USE_NTLM`.
- Depends on `curl_ntlm_core.h`, base64 utilities, the generic auth layer in `vauth/vauth.h`, connection/url state, and string parsing/tracing helpers.
- Contains Windows SSPI-specific branches and endpoint-binding support hooks.

## Integration Points
- Called by higher-level HTTP auth selection code whenever NTLM is chosen or challenged.
- Writes directly into `data->req.userpwd` or `data->req.proxyuserpwd`, allowing generic HTTP header assembly to remain auth-scheme agnostic.
- The connection-bound state enums make NTLM sensitive to connection reuse and proxy tunneling behavior.

## Risks
- NTLM is a multi-step handshake with state carried across requests and responses; state drift can cause incorrect retries or spurious access-denied failures.
- Host and proxy handling share logic but differ in credential source and target header strings, so one path can regress independently.
- Windows-specific initialization is explicitly noted as not thread-safe if global init was not done beforehand.

## Test/Build Signals
- Compiled only when HTTP is enabled and `USE_NTLM` is configured.
- Useful validation signals include challenge decode into `TYPE2`, correct type-1/type-3 emission, proxy/authhost separation, and suppression of further headers in `NTLMSTATE_LAST`.
