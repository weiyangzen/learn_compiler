# Research: sources/cmake/Utilities/cmcurl/lib/vauth/vauth.c

## Purpose
This file is shared plumbing for libcurl's authentication layer. It provides SPN construction, username-domain inspection, redirect-sensitive host checks, and connection-scoped metadata allocation/destruction for the various auth backends.

## Important APIs and Data Structures
- `Curl_auth_build_spn`: constructs service principal names in platform-specific formats.
- `Curl_auth_user_contains_domain`: validates whether a username string already embeds a Windows-style domain or UPN component.
- `Curl_auth_allowed_to_host`: enforces whether sensitive auth state may be sent to the current host after redirects.
- `Curl_auth_ntlm_get` / `Curl_auth_ntlm_remove`: create or remove connection metadata for NTLM, with separate keys for proxy and origin auth.
- `Curl_auth_krb5_get`: allocates connection metadata for Kerberos/GSSAPI.
- `Curl_auth_gsasl_get`: allocates connection metadata for GSASL.
- `Curl_auth_nego_get`: allocates SPNEGO metadata, again with separate proxy/origin keys.
- Internal destructors call backend-specific cleanup functions before freeing the state object.

## Control Flow
SPN construction is split by platform. Non-SSPI builds can emit `service/host@realm`, `service/host`, or `service@realm`. The SSPI variant ignores `realm`, formats `service/host` in UTF-8, and converts it to `TCHAR`.

`Curl_auth_allowed_to_host` checks whether the current request is part of a redirect chain and, if so, whether the caller explicitly allowed cross-host auth or the redirect target still matches the original host, port, and scheme. That function is an important safety gate for reusing credentials.

Each `*_get` helper follows the same pattern: look up a connection metadata entry by key, allocate and zero a backend-specific struct if missing, and register a destructor with `Curl_conn_meta_set`. Removal for NTLM is explicit because proxy and origin state may need independent reset.

## Dependencies
- `vauth/vauth.h` for struct declarations and cleanup prototypes.
- `curlx/multibyte.h` for UTF-8 to `TCHAR` conversion on Windows.
- `url.h` for connection and host data structures.
- Connection metadata helpers such as `Curl_conn_meta_get`, `Curl_conn_meta_set`, and `Curl_conn_meta_remove`.

## Integration Points
- Every auth backend in the listed `vauth` directory depends on this file for persistent per-connection state allocation or SPN generation.
- Redirect handling through `Curl_auth_allowed_to_host` connects the auth layer to HTTP redirect policy in `struct Curl_easy`.
- The metadata keys defined in `vauth.h` are realized here and form the contract between protocol code and backend-specific auth state.

## Risks
- The file centralizes state ownership. If any backend cleanup function is incomplete, the destructor pattern here will still leak or retain sensitive data.
- The redirect safety check is critical: mistakes here would expose credentials across hosts or, conversely, break legitimate redirect auth reuse.
- The Windows and non-Windows SPN builders intentionally differ, so backend callers must pass host versus realm arguments consistently.

## Test and Build Signals
- Much of the file is conditionally compiled per backend feature macro, so build coverage depends on many configuration combinations.
- The metadata allocator/destructor pattern is simple but high impact; integration tests that connect, authenticate, reuse, and tear down connections exercise this code indirectly.
- `Curl_auth_allowed_to_host` is a behavioral policy point that merits redirect-focused tests rather than unit-only coverage.
