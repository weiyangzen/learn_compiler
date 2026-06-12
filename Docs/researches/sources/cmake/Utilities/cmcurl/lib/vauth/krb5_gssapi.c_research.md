# Research: sources/cmake/Utilities/cmcurl/lib/vauth/krb5_gssapi.c

## Purpose
This file implements Kerberos V5 SASL authentication through a generic GSS-API library. It handles initial security-context establishment and the follow-up security-layer negotiation token defined by RFC 4752.

## Important APIs and Data Structures
- `Curl_auth_is_gssapi_supported`: returns `TRUE` when this backend is compiled in.
- `Curl_auth_create_gssapi_user_message`: establishes or advances the GSS security context and emits the user token.
- `Curl_auth_create_gssapi_security_message`: unwraps the server's security-layer token, validates it, builds the reply, and wraps it back.
- `Curl_auth_cleanup_gssapi`: deletes the GSS context and imported SPN name.
- `struct kerberos5data` from `vauth.h` holds `gss_ctx_id_t context` and `gss_name_t spn` on this backend.

## Control Flow
The initial user-token path lazily imports the SPN using `Curl_auth_build_spn(service, NULL, host)`, optionally consumes a server challenge token, and then calls `Curl_gss_init_sec_context` with the Kerberos mechanism OID. Successful output tokens are copied into a `bufref`; if mutual authentication is requested and no token is produced, an empty token is returned instead of `NULL`.

The security-layer path expects a non-empty server challenge, unwraps it with `gss_unwrap`, requires exactly four bytes of decoded security metadata, insists that the `GSSAUTH_P_NONE` layer is permitted, forces client receive size to zero, appends optional `authzid`, and re-wraps the message with `gss_wrap`.

Cleanup resets both persistent objects so connection-scoped auth state can be reused safely later.

## Dependencies
- `vauth/vauth.h` for API declarations and `struct kerberos5data`.
- `curl_sasl.h` for security-layer constants such as `GSSAUTH_P_NONE`.
- `curl_gssapi.h` for wrapper helpers, mechanism OIDs, and error logging.
- `curl_trc.h` for diagnostics.
- System GSS-API headers and libraries.

## Integration Points
- `vauth.c` exposes connection metadata allocation through `Curl_auth_krb5_get`.
- Higher-level SASL protocol code can feed the initial server challenge to `Curl_auth_create_gssapi_user_message` and the later security-layer challenge to `Curl_auth_create_gssapi_security_message`.
- `version.c` reports GSS-API and Kerberos build features separately, so this backend contributes to runtime capability reporting.

## Risks
- The file ignores explicit `userp` and `passwdp` and depends on the credential cache or external GSS configuration, which is correct for many Kerberos flows but can surprise callers expecting direct password use.
- Security-layer support is deliberately minimal: only "no protection layer" is accepted.
- SPN construction uses `service@host` semantics via `Curl_auth_build_spn(service, NULL, host)`, so interoperability depends on that helper matching target library expectations.
- Empty or malformed security-layer tokens are treated as content-encoding failures, which is strict but can make broken peers hard to distinguish from transport corruption.

## Test and Build Signals
- Compiled only when both `HAVE_GSSAPI` and `USE_KERBEROS5` are defined.
- Apple-specific diagnostic suppression indicates known deprecated declarations in system GSS headers.
- The code has clear error surfaces through GSS status logging and RFC 4752 validation branches, making handshake integration tests especially valuable.
