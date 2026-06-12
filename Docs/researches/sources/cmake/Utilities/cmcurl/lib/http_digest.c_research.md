# Research: sources/cmake/Utilities/cmcurl/lib/http_digest.c

## Purpose
`http_digest.c` handles HTTP Digest authentication challenge parsing and authorization header generation for both origin-server and proxy authentication paths.

## Important APIs/Data Structures
- `Curl_input_digest()`: parses a `Digest ...` challenge from a `WWW-Authenticate` or `Proxy-Authenticate` header into the relevant `struct digestdata`.
- `Curl_output_digest()`: creates the corresponding `Authorization: Digest ...` or `Proxy-Authorization: Digest ...` header using request method, URI path, credentials, and stored challenge state.
- `Curl_http_auth_cleanup_digest()`: releases both host and proxy digest auth state stored on the `Curl_easy`.
- Key state is external to this file: `data->state.digest`, `data->state.proxydigest`, `data->req.userpwd`, `data->req.proxyuserpwd`, and the `struct auth` flags that record completion and IE-style behavior.

## Control Flow
- `Curl_input_digest()` first verifies that the header starts with `Digest` and that the prefix is followed by whitespace. It then skips the scheme token and delegates actual challenge parsing to `Curl_auth_decode_digest_http_message()`.
- `Curl_output_digest()` selects host or proxy state, clears any previously allocated auth header string, normalizes missing username/password to empty strings, and checks whether a challenge is available.
- If no challenge is present, it leaves `authp->done` false and returns success so higher-level HTTP logic can continue without a digest header yet.
- When `authp->iestyle` is set, the URI used for hashing is truncated at the query delimiter to mimic old Internet Explorer behavior required by some servers.
- The function then duplicates the effective URI path, calls `Curl_auth_create_digest_http_message()` to build the auth payload, prefixes it with the correct header name, stores it into the request state, and marks the auth exchange done.
- Cleanup simply delegates to `Curl_auth_digest_cleanup()` for both server and proxy digest caches.

## Dependencies
- Internal state definitions from `urldata.h`.
- String prefix/case helpers from `strcase.h` and `curlx/strparse.h`.
- Digest parser/generator primitives from `vauth/vauth.h`.

## Integration Points
- Called by HTTP auth negotiation code when a Digest challenge is encountered or when a request needs a Digest authorization header.
- Writes directly into `data->req.userpwd` or `data->req.proxyuserpwd`, which are later appended into the outgoing HTTP header block.
- Uses `struct auth` flags from the generic auth subsystem to coordinate multi-round challenge handling.

## Risks
- IE-style URI hashing is compatibility-driven and changes the wire output materially; wrong toggling breaks interoperability with one side or the other.
- The function silently returns success with `authp->done = FALSE` when no challenge exists, so callers must honor that state rather than assuming an auth header was generated.
- Host and proxy logic are very similar but branch separately; regressions can affect only one path.

## Test/Build Signals
- Compiled only when both HTTP and Digest auth are enabled.
- Expected validation signals are correct header parsing, correct host/proxy header selection, IE-style query stripping, and cleanup of both digest caches.
- Error mapping is tight: malformed challenge prefixes return `CURLE_BAD_CONTENT_ENCODING`, and allocation failures propagate directly.
