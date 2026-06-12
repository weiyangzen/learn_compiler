# Research: sources/cmake/Utilities/cmcurl/lib/vauth/cleartext.c

## Purpose
`vauth/cleartext.c` implements simple SASL-style cleartext message constructors for authentication mechanisms that do not need challenge hashing. It covers PLAIN, LOGIN, and EXTERNAL payload formatting for IMAP, SMTP, POP3, and OpenLDAP-enabled LDAP builds.

## Important APIs/data structures
- `Curl_auth_create_plain_message` builds a PLAIN auth blob in the form `authzid NUL authcid NUL passwd`.
- `Curl_auth_create_login_message` exposes a LOGIN payload by referencing the raw username or password string.
- `Curl_auth_create_external_message` reuses the LOGIN formatting path for EXTERNAL auth.
- All outputs are delivered through `struct bufref *out`, using `Curl_bufref_set` to install the generated buffer and its ownership semantics.
- The file uses `CURL_MAX_INPUT_LENGTH` from `urldata.h` to reject oversized credentials.

## Control flow
`Curl_auth_create_plain_message` computes individual string lengths, rejects any field longer than `CURL_MAX_INPUT_LENGTH`, formats the combined payload with `curl_maprintf`, and stores the result in `out` with a `curl_free` destructor. The length passed to `Curl_bufref_set` includes the embedded NUL separators, so callers can treat the output as binary-safe SASL data.

`Curl_auth_create_login_message` and `Curl_auth_create_external_message` are intentionally lightweight. They do not allocate or copy; they point the `bufref` at the caller-provided string with a `NULL` destructor, which means the caller retains ownership of the underlying memory.

## Dependencies
- Gated behind protocol feature macros so it only builds when at least one relevant SASL-capable protocol is enabled.
- Includes `vauth/vauth.h` for the exported auth helper declarations and `struct bufref`.
- Uses `curl_maprintf`, `Curl_bufref_set`, `strlen`, and the shared input-length limit from libcurl core headers.

## Integration points
- Called by higher-level authentication state machines in mail and directory protocols when they need already-encoded cleartext mechanism payloads.
- The binary-safe `bufref` output plugs into command emission code that may base64-encode or otherwise transmit the payload over protocol-specific channels.
- Reusing the LOGIN helper for EXTERNAL keeps the calling convention uniform across simple auth mechanisms.

## Risks
- PLAIN auth embeds NUL separators, so any caller that later treats the output as a C string instead of a length-delimited buffer will truncate or mis-handle it.
- LOGIN and EXTERNAL outputs borrow caller-owned memory. If callers assume ownership was transferred, they can create dangling references or double frees.
- The file intentionally handles credentials in cleartext, so misuse in logging or tracing paths would expose secrets immediately.

## Test/build signals
- Build coverage depends on enabling at least one of IMAP, SMTP, POP3, or OpenLDAP-backed LDAP support.
- Good runtime signals are auth handshake tests that validate exact payload length and content, especially the embedded NUL layout for PLAIN.
- The explicit size guard against `CURL_MAX_INPUT_LENGTH` should be exercised by negative tests to confirm oversized inputs fail with `CURLE_TOO_LARGE`.
