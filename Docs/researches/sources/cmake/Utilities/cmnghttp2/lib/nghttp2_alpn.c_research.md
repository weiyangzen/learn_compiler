# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_alpn.c

## Purpose

`nghttp2_alpn.c` implements the server-side helper logic that scans a peer-provided ALPN protocol list and selects either HTTP/2 (`h2`) or, as a fallback, `http/1.1`. It is the concrete implementation behind the public declarations exposed from `nghttp2.h`.

## Important APIs/Data Structures

- The internal helper `select_alpn()` performs linear scanning over a length-prefixed ALPN token buffer.
- `nghttp2_select_next_protocol()` is the legacy exported helper. It returns `1` for HTTP/2, `0` for HTTP/1.1, and `-1` for no overlap.
- `nghttp2_select_alpn()` is the newer exported helper with the same selection behavior but a `const unsigned char **out` output type.
- The file relies on `NGHTTP2_PROTO_ALPN` and `NGHTTP2_PROTO_ALPN_LEN` from the public header and defines its own local `NGHTTP2_HTTP_1_1_ALPN` wire-format token.

## Control Flow

- `select_alpn()` walks the input token list by advancing `i` with `in[i] + 1`, treating each entry as a one-byte length followed by raw bytes.
- For each position, it compares the candidate token against the requested wire-format key using `memcmp()`.
- On match, it points the output at the token payload (`&in[i + 1]`), copies the token length from `in[i]`, and returns `0`.
- `nghttp2_select_next_protocol()` first looks for the HTTP/2 ALPN token. If found, it returns `1`. If not, it looks for `http/1.1` and returns `0` on success. Otherwise it returns `-1`.
- `nghttp2_select_alpn()` follows the same ordering and return semantics, differing only in its const-correct output type.

## Dependencies

- Direct includes are the local header `nghttp2_alpn.h` and the C library header `string.h`.
- Through `nghttp2_alpn.h`, this implementation depends on `<nghttp2/nghttp2.h>` for exported declarations and protocol constants.
- The file has no direct TLS dependency; it operates purely on ALPN wire-format byte arrays handed in by a TLS stack or test harness.

## Integration Points

- TLS integrations call one of the exported helpers from an ALPN selection callback, using the peer-offered protocol list as input.
- The functions bridge TLS-layer protocol negotiation to nghttp2 session setup by telling the caller whether HTTP/2 was selected before any HTTP/2 frames are exchanged.
- The deprecated `nghttp2_select_next_protocol()` exists to preserve compatibility for older callers while steering new code toward `nghttp2_select_alpn()`.

## Risks

- `select_alpn()` assumes the input is a valid ALPN vector. If `in[i]` is zero, the loop does not advance and can become non-terminating. The public API documentation implies valid TLS ALPN formatting, but this implementation does not defensively reject malformed zero-length entries.
- The loop condition only checks `i + keylen <= inlen`, not whether the current token length itself fits in the remaining buffer before the next step. Correctness depends on the caller providing a well-formed length-prefixed list.
- The legacy function casts away constness when assigning `out`, which is safe only if callers treat the result as read-only payload.
- The selection policy is intentionally narrow: only `h2` and `http/1.1` are recognized in this file.

## Test/Build Signals

- The implementation is small and deterministic, which makes it a good candidate for unit tests over ALPN byte vectors and malformed inputs.
- The file’s existence alongside public declarations in `nghttp2.h` shows that ALPN negotiation is treated as a stable exported helper rather than ad hoc sample code.
- No tests or build commands were run for this task; conclusions come from direct code inspection of this implementation and its paired header declarations.
