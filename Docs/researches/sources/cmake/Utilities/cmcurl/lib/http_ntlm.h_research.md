# Research: sources/cmake/Utilities/cmcurl/lib/http_ntlm.h

## Purpose
`http_ntlm.h` declares the internal HTTP NTLM authentication hooks.

## Important APIs/Data Structures
- `Curl_input_ntlm(struct Curl_easy *data, bool proxy, const char *header)`: parses an incoming NTLM challenge.
- `Curl_output_ntlm(struct Curl_easy *data, bool proxy)`: creates the next outgoing NTLM authorization header.

## Control Flow
- The API reflects the NTLM handshake model: parse incoming state first, then generate the correct follow-up token from the updated connection state.
- The `proxy` switch selects whether the operation targets origin-server or proxy NTLM state.

## Dependencies
- Requires `curl_setup.h`.
- Available only when HTTP support is enabled and `USE_NTLM` is defined.

## Integration Points
- Included by the generic HTTP auth subsystem and any code that needs to react to `WWW-Authenticate: NTLM` or `Proxy-Authenticate: NTLM`.
- The simple interface hides that the real state lives on `Curl_easy` and `connectdata`.

## Risks
- Since the API exposes no explicit state object, correctness depends on callers using the right connection/request context.

## Test/Build Signals
- Conditional compilation removes the declarations entirely when NTLM is not built in.
- Linkage should resolve directly to `http_ntlm.c` in NTLM-enabled builds.
