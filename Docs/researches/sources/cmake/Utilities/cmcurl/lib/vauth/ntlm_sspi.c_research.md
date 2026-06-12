# Research: sources/cmake/Utilities/cmcurl/lib/vauth/ntlm_sspi.c

## Purpose
This file provides the Windows SSPI NTLM backend. Instead of constructing NTLM messages manually, it lets the OS security package create Type 1 and Type 3 tokens while libcurl manages challenge storage, credential handles, and cleanup.

## Important APIs and Data Structures
- `Curl_auth_is_ntlm_supported`: probes the `NTLM` security package.
- `Curl_auth_create_ntlm_type1_message`: allocates SSPI state, acquires credentials, builds an SPN, and emits the initial Type 1 token.
- `Curl_auth_decode_ntlm_type2_message`: stores the raw Type 2 challenge token for later consumption.
- `Curl_auth_create_ntlm_type3_message`: feeds the stored challenge back into SSPI and copies out the final Type 3 token.
- `Curl_auth_cleanup_ntlm`: releases context, credentials, identity, tokens, and SPN.
- `struct ntlmdata` from `vauth.h` is SSPI-backed here and includes optional Schannel endpoint bindings, credential/context handles, identity storage, token buffers, challenge cache, and SPN.

## Control Flow
The first step is `Curl_auth_create_ntlm_type1_message`. It clears previous state, queries the NTLM package for maximum token size, allocates an output buffer, optionally builds a user identity from `userp` and `passwdp`, acquires outbound credentials, allocates a context handle, builds an SPN, and calls `InitializeSecurityContext` with no input token. The returned token is referenced directly from `ntlm->output_token`.

`Curl_auth_decode_ntlm_type2_message` is intentionally minimal: it only validates that a challenge is present and stores a private copy.

`Curl_auth_create_ntlm_type3_message` then constructs the input security-buffer descriptor from the saved challenge and, when Schannel endpoint bindings are available, may append channel binding data as a second input buffer. It calls `InitializeSecurityContext` again on the existing context to obtain the Type 3 response, copies that token into the outgoing `bufref`, and finally clears all NTLM state.

## Dependencies
- `vauth/vauth.h` for interfaces and `struct ntlmdata`.
- `curl_ntlm_core.h` is included, but this file does not build message bytes manually; it relies on SSPI.
- `curl_trc.h` and `curlx/strdup.h` for diagnostics and utilities.
- Windows SSPI support functions such as `Curl_create_sspi_identity`, `Curl_sspi_free_identity`, and `Curl_pSecFn`.

## Integration Points
- `vauth.c` manages connection-scoped origin/proxy NTLM state objects.
- Optional `sslContext` ties this auth backend to Schannel when IIS extended protection requires endpoint bindings.
- The broader auth layer can use the same `Curl_auth_*ntlm*` interface regardless of whether the build uses software NTLM or SSPI.

## Risks
- This backend keeps both the server challenge and credential/context handles in memory until cleanup; it depends on callers following the normal handshake lifecycle.
- Failure handling is coarser than the software backend because SSPI abstracts away protocol detail.
- Endpoint binding support is conditional and platform-dependent, so behavior against IIS can vary across Windows versions and TLS backends.
- `Curl_auth_create_ntlm_type1_message` returns the SSPI-owned output buffer directly through `bufref` without a free callback, so later cleanup sequencing matters.

## Test and Build Signals
- Compiled only with both `USE_WINDOWS_SSPI` and `USE_NTLM`.
- The code explicitly logs Type 3 handshake status codes, which helps distinguish peer rejection from memory exhaustion.
- Integration tests should cover both normal NTLM exchanges and the endpoint-binding path guarded by `SECPKG_ATTR_ENDPOINT_BINDINGS`.
