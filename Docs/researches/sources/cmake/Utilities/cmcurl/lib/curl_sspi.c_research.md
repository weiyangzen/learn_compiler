# Research: sources/cmake/Utilities/cmcurl/lib/curl_sspi.c

## Purpose
- Implements Windows SSPI bootstrap and credential-identity construction used by Windows authentication paths.

## Important APIs/Data Structures
- Global dispatch pointer `Curl_pSecFn` stores the SSPI function table returned by `InitSecurityInterface()`.
- Main functions are `Curl_sspi_global_init`, `Curl_sspi_global_cleanup`, `Curl_create_sspi_identity`, and `Curl_sspi_free_identity`.
- `Curl_create_sspi_identity` fills `SEC_WINNT_AUTH_IDENTITY` fields for user, domain, password, lengths, and Unicode/ANSI flags.

## Control Flow
- `Curl_sspi_global_init` lazily initializes the SSPI dispatch table and fails with `CURLE_FAILED_INIT` if it cannot be obtained.
- `Curl_create_sspi_identity` converts the input username to TCHAR form, splits `domain\\user` or `domain/user`, duplicates each component, converts the password, populates lengths, and unwinds allocations on every failure path.
- `Curl_sspi_free_identity` releases the three owned buffers and leaves the struct storage itself to the caller.

## Dependencies
- Enabled only under `USE_WINDOWS_SSPI`.
- Depends on `curl_sspi.h`, `curlx/strdup.h`, and `curlx/multibyte.h` for duplication and UTF-8/TCHAR conversion.

## Integration Points
- Supplies the identity blobs consumed by higher-level NTLM/Negotiate/Kerberos authentication code on Windows.
- The global dispatch table lets callers invoke SSPI without directly linking every SSPI routine at build time.

## Risks
- Credential parsing assumes the first slash or backslash separates domain and user; unusual usernames containing those characters could be problematic.
- This code owns secret-bearing password buffers until freed, so lifetime/cleanup discipline matters.
- Only a subset of the header-declared SSPI helpers is implemented here, so related functionality is split across other files or omitted in this subset.

## Test/Build Signals
- Build signal is Windows-only compilation with `USE_WINDOWS_SSPI`.
- The many allocation and conversion failure paths suggest value in fault-injection or auth regression tests, but no direct unit-test marker appears here.

