# Research: sources/cmake/Utilities/cmcurl/lib/vauth/krb5_sspi.c

## Purpose
This file provides the Windows SSPI implementation of the Kerberos V5 SASL mechanism. It mirrors the GSS-API backend conceptually but uses SSPI credentials, contexts, message wrapping, and package size queries.

## Important APIs and Data Structures
- `Curl_auth_is_gssapi_supported`: probes the `Kerberos` security package.
- `Curl_auth_create_gssapi_user_message`: establishes or advances the Kerberos SSPI context and returns the emitted token.
- `Curl_auth_create_gssapi_security_message`: decrypts the server security-layer message, validates it, and encrypts the client response.
- `Curl_auth_cleanup_gssapi`: releases the SSPI context, credentials, identity, SPN, and token buffer.
- `struct kerberos5data` in `vauth.h` contains SSPI-specific fields here: `CredHandle *credentials`, `CtxtHandle *context`, `TCHAR *spn`, identity storage, `token_max`, and `BYTE *output_token`.

## Control Flow
The initial token function lazily builds the SPN, queries the Kerberos package for token size, allocates a reusable output buffer, optionally creates an explicit SSPI identity, acquires outbound credentials, and allocates a persistent context handle. It then feeds an optional challenge into `InitializeSecurityContext`, updating the stored context if the returned handle differs, and returns either the response token, an empty token for mutual-auth completion, or `NULL` for completion without payload.

The security-message function starts from a non-empty wrapped challenge. It queries context sizes, decrypts the message with `DecryptMessage`, requires a four-byte decoded payload, checks that the server allows `KERB_WRAP_NO_ENCRYPT`, builds the four-byte reply plus optional `authzid`, and re-encrypts it with `EncryptMessage`. Because SSPI returns separate trailer/data/padding buffers, the code flattens them into one outbound blob before returning it.

## Dependencies
- `vauth/vauth.h` for shared API and state definitions.
- `curl_trc.h` for `infof`/`failf`.
- Windows SSPI functions through `Curl_pSecFn`.
- `Curl_auth_build_spn`, `Curl_create_sspi_identity`, and `Curl_sspi_free_identity` from the wider auth/SSPI support layer.

## Integration Points
- `vauth.c` provides connection-level allocation for `struct kerberos5data`.
- The SASL driver can persist this object across the multi-step Kerberos exchange.
- Version reporting in `version.c` will expose both SSPI and Kerberos capability bits when this backend is compiled.

## Risks
- This backend keeps reusable buffers and credential handles in `struct kerberos5data`; missed cleanup would retain sensitive state.
- Only the no-encryption security layer is accepted, so peers expecting signed or encrypted SASL protection layers will fail.
- The code distinguishes insufficient memory from generic SSPI failures but otherwise collapses many protocol-specific conditions into `CURLE_AUTH_ERROR`.
- `userp`/`passwdp` are optional; if omitted, the code silently falls back to the current Windows user, which affects behavior across service contexts.

## Test and Build Signals
- Compiled only when both `USE_WINDOWS_SSPI` and `USE_KERBEROS5` are set.
- Package probing and context-size querying give strong runtime failure signals for misconfigured Windows environments.
- The multipart wrap/unwrap path and mutual-auth empty-token branch are important integration-test targets because they do not exist in the simpler software backends.
