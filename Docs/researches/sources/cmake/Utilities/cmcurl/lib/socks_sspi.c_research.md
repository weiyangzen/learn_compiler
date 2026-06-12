# Research: sources/cmake/Utilities/cmcurl/lib/socks_sspi.c

## Purpose
Provides the Windows SSPI implementation of SOCKS5 GSS-API-style authentication and protection negotiation, paralleling the GSSAPI backend with Win32 security APIs.

## Important APIs/Data Structures
- `check_sspi_err()` logs SSPI `SECURITY_STATUS` failures using `Curl_sspi_strerror()`.
- `socks5_sspi_setup()`, `socks5_sspi_loop()`, and `socks5_sspi_encrypt()` break the handshake into credential acquisition, security-context token exchange, and protection-level negotiation.
- `Curl_SOCKS5_gssapi_negotiate()` is the exported backend entry point despite being SSPI-based, preserving the common call site in `socks.c`.
- Uses `CredHandle`, `CtxtHandle`, `SecBuffer`, `SecBufferDesc`, and `SecPkgContext_Sizes`.

## Control Flow
- Acquires outbound Kerberos credentials and builds a service name from proxy configuration.
- Forces the socket blocking, then repeatedly calls `InitializeSecurityContext()` while exchanging SOCKS authentication tokens.
- Queries credential attributes to log the authenticated user.
- Negotiates protection level, either via the NEC compatibility branch or via `EncryptMessage`/`DecryptMessage`.
- Restores nonblocking mode and releases the SSPI context and credentials on both success and failure paths.

## Dependencies
- Compiles only with `USE_WINDOWS_SSPI` and proxy support enabled.
- Depends on `curl_sspi.h`, `curlx/multibyte.h`, `strerror.h`, `curlx/nonblock.h`, and `socks.h`.
- Reuses `Curl_blockread_all()` from the shared SOCKS layer.

## Integration Points
- Selected by `socks.c` under `USE_WINDOWS_SSPI` as the SOCKS5 GSSAPI negotiation implementation.
- Uses `Curl_sspi_strerror()` from `strerror.c` for human-readable failure messages.
- Converts between UTF-8 and TCHAR service/user strings to bridge curl configuration and Windows security APIs.

## Risks
- Like the GSSAPI backend, it temporarily abandons nonblocking behavior during authentication.
- The code allocates and concatenates encrypted token fragments manually; length-accounting mistakes would corrupt the handshake.
- Success logs note that granted integrity/confidentiality protection is "BUT NOT USED", making capability/behavior mismatch explicit.

## Test/Build Signals
- Build guard is `#if defined(USE_WINDOWS_SSPI) && !defined(CURL_DISABLE_PROXY)`.
- Heavy SSPI branch coverage depends on Windows-specific integration testing; no explicit unit-test markers appear in the file.
