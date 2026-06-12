# Research: sources/cmake/Utilities/cmcurl/lib/vauth/digest.c

## Purpose
This file implements libcurl's non-SSPI Digest authentication paths. It covers both SASL `DIGEST-MD5` token generation for protocols such as SMTP/IMAP/POP3 and HTTP Digest challenge parsing plus response generation for RFC 7616 style exchanges. It is the main software fallback when `CURL_DISABLE_DIGEST_AUTH` is not set and Windows SSPI is not in use.

## Important APIs and Data Structures
- `Curl_auth_digest_get_pair`: low-level parser for `key=value` pairs with quoted-string and escaping support. `digest_sspi.c` reuses it.
- `Curl_auth_is_digest_supported`: compile-time capability probe that always returns `TRUE` on this path.
- `Curl_auth_create_digest_md5_message`: builds SASL `DIGEST-MD5` responses from server challenge attributes.
- `Curl_auth_decode_digest_http_message`: parses HTTP Digest challenge attributes into a mutable `struct digestdata`.
- `Curl_auth_create_digest_http_message`: dispatches HTTP response generation to MD5, SHA-256, or SHA-512/256 hashing depending on `digest->algo`.
- `Curl_auth_digest_cleanup`: frees persistent Digest state and restores defaults.
- Internal helpers:
  - `auth_digest_get_key_value` and `auth_decode_digest_md5_message` for challenge decoding.
  - `auth_digest_get_qop_values` for bitmasking supported `qop` values.
  - `auth_digest_string_quoted` for RFC-compatible escaping.
  - `auth_create_digest_http_message` for the shared HTTP hashing and header assembly flow.
  - `auth_digest_md5_to_ascii` and `auth_digest_sha256_to_ascii` for hex encoding.
- `struct digestdata` is not defined in the listed files, but its effective fields can be inferred from use here: `nonce`, `cnonce`, `realm`, `opaque`, `qop`, `algorithm`, `nc`, `algo`, `stale`, and `userhash`.
- Local algorithm constants encode both hash choice and `-sess` semantics through `SESSION_ALGO`.

## Control Flow
For SASL `DIGEST-MD5`, `Curl_auth_create_digest_md5_message` first decodes the challenge, insists on `algorithm=md5-sess`, requires `qop=auth`, generates a random `cnonce`, computes `H(A1)`, `H(A2)`, and the final response hash, then formats the comma-separated response string into a `bufref`.

For HTTP Digest, the flow is stateful. `Curl_auth_decode_digest_http_message` clears prior state, parses known directives, chooses a supported `qop` preference (`auth` before `auth-int`), maps algorithm strings to internal constants, records `stale=true`, and rejects malformed or inconsistent restarts. `Curl_auth_create_digest_http_message` then chooses the right hash backend and calls `auth_create_digest_http_message`, which lazily initializes `cnonce`, computes A1 and A2 according to algorithm and `qop`, increments `nc` after successful `qop` responses, escapes quoted fields, and appends optional `opaque`, `algorithm`, and `userhash=true` directives.

## Dependencies
- `vauth/vauth.h` for exported auth interfaces and `struct digestdata` declaration.
- `vauth/digest.h` for pair parsing limits and prototype sharing.
- `curl_md5.h`, `curl_sha256.h`, `curl_sha512_256.h` for hash implementations.
- `curlx/base64.h` for base64-encoded `cnonce` generation in HTTP mode.
- `curlx/strparse.h` for token parsing helpers.
- `rand.h` for `Curl_rand_hex` and `Curl_rand_bytes`.
- Curl string/memory utilities such as `curl_maprintf`, `curlx_strdup`, `curlx_dyn_*`, and `Curl_bufref_*`.

## Integration Points
- HTTP authentication code can keep a `struct digestdata` across requests and feed it through decode/create/cleanup calls.
- `digest_sspi.c` shares `Curl_auth_digest_get_pair` and the size constants from `digest.h`, so this file also serves as a parser utility provider.
- The response builders return ownership through `struct bufref` or `char **outptr`, matching the surrounding auth framework in `vauth.h`.

## Risks
- The HTTP implementation explicitly accepts `auth-int` but hashes an empty entity body and comments that PUT/POST are not supported for it, so behavior can diverge from servers expecting true body-integrity coverage.
- `DIGEST-MD5` support is intentionally narrow: only `md5-sess` and `qop=auth` are accepted.
- `struct digestdata` is stateful; misuse of decode/create ordering or skipped cleanup can retain nonce/cnonce state across requests.
- Repeated malformed challenges are treated as credential failures when a nonce changes without `stale=true`, which is correct for normal flows but sensitive to broken peers.
- SHA-512/256 support is compile-time gated and returns `CURLE_NOT_BUILT_IN` when advertised by a server but not built locally.

## Test and Build Signals
- Entire file is excluded by `CURL_DISABLE_DIGEST_AUTH`; the HTTP hashing matrix also depends on `CURL_HAVE_SHA512_256`.
- The code has strong runtime validation signals: it returns `CURLE_BAD_CONTENT_ENCODING` for malformed challenges, `CURLE_OUT_OF_MEMORY` on allocation failures, and `CURLE_NOT_BUILT_IN` for unsupported algorithms.
- Comments reference specific protocol examples and RFC behaviors, especially around quoting and nonce handling.
- There are no self-contained tests in this file; confidence depends on higher-level auth tests exercising header parsing, stale handling, and algorithm negotiation.
