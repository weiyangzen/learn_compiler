# Research: sources/cmake/Utilities/cmcurl/lib/vauth/spnego_sspi.c

## Purpose
This file is the Windows SSPI implementation of SPNEGO / Negotiate authentication. It handles package probing, challenge decoding, SSPI context advancement, optional endpoint bindings, and response base64 encoding.

## Important APIs and Data Structures
- `Curl_auth_is_spnego_supported`: probes the `Negotiate` security package.
- `Curl_auth_decode_spnego_message`: decodes an optional base64 challenge, initializes or advances the SSPI context, and stores the output token plus SSPI status.
- `Curl_auth_create_spnego_message`: base64-encodes the stored output token.
- `Curl_auth_cleanup_spnego`: releases credentials, context, identity, SPN, output buffer, and resets state flags.
- `struct negotiatedata` from `vauth.h` includes SSPI fields on this path: `status`, `credentials`, `context`, `identity`, `p_identity`, `spn`, `token_max`, `output_token`, `output_token_length`, and optional `sslContext`.

## Control Flow
The decode function manages most of the handshake. It first rejects the case where the client context already completed successfully but the server still re-challenges. It then lazily creates the SPN, allocates an output buffer sized from the Negotiate package, optionally creates explicit credentials from the provided username and password, and allocates a persistent context handle.

If the server sent a challenge, the code base64-decodes it and prepares a `SecBufferDesc` for SSPI. When Schannel endpoint bindings are available, it may append a second input buffer carrying channel-binding data from the TLS context. The function then calls `InitializeSecurityContext` with `ISC_REQ_CONFIDENTIALITY`, optionally completes the token with `CompleteAuthToken`, and records the emitted token length for later encoding.

`Curl_auth_create_spnego_message` is a pure encoding step, turning the stored binary token into base64 and rejecting empty results.

## Dependencies
- `vauth/vauth.h` for API and state definitions.
- `curlx/base64.h` for base64 conversion.
- `curl_trc.h` and `strerror.h` for diagnostics.
- Windows SSPI helpers through `Curl_pSecFn`, `Curl_create_sspi_identity`, and `Curl_sspi_free_identity`.

## Integration Points
- `vauth.c` stores SPNEGO state on the connection, including a separate proxy key.
- Optional `sslContext` connects this code to Schannel endpoint-binding support, which matters for IIS extended protection.
- The generic auth layer can call the same `Curl_auth_decode_spnego_message` and `Curl_auth_create_spnego_message` interfaces regardless of whether the build uses GSS-API or SSPI.

## Risks
- The file mixes stateful context reuse, binary token buffers, and optional TLS channel binding data, so sequencing bugs would be hard to diagnose.
- Like other SSPI backends, most protocol details are opaque once handed to `InitializeSecurityContext`; failure reporting is largely package-status based.
- Empty or `"="` challenges are treated specially, which is necessary for HTTP Negotiate flows but a subtle branch to preserve.

## Test and Build Signals
- Compiled only with `USE_WINDOWS_SSPI` and `USE_SPNEGO`.
- The code emits detailed SSPI failure strings for both `InitializeSecurityContext` and `CompleteAuthToken`.
- Endpoint-binding behavior under `SECPKG_ATTR_ENDPOINT_BINDINGS` is a distinct interoperability branch worth explicit testing.
