# Research: sources/cmake/Utilities/cmcurl/lib/vauth/digest_sspi.c

## Purpose
This file implements Windows SSPI-backed Digest authentication. It covers both SASL `DIGEST-MD5` token generation through the system security package and HTTP Digest authentication using SSPI's HTTP-style context handling, including context reuse across requests.

## Important APIs and Data Structures
- `Curl_auth_is_digest_supported`: probes the Windows `Digest` security package with `QuerySecurityPackageInfo`.
- `Curl_auth_create_digest_md5_message`: generates SASL `DIGEST-MD5` response tokens using `InitializeSecurityContext`.
- `Curl_override_sspi_http_realm`: derives the SSPI identity domain from the Digest `realm` directive when the caller did not specify one.
- `Curl_auth_decode_digest_http_message`: caches the raw challenge and handles repeat-challenge versus `stale=true` logic.
- `Curl_auth_create_digest_http_message`: either signs a request with an existing HTTP Digest security context or creates a new one with `ISC_REQ_USE_HTTP_STYLE`.
- `Curl_auth_digest_cleanup`: frees challenge state, cached credentials, and the HTTP security context.
- `struct digestdata` is not defined in the listed files, but this implementation clearly uses `input_token`, `input_token_len`, `http_context`, `user`, and `passwd` in addition to generic Digest lifecycle management.

## Control Flow
Capability detection is simple: query the `Digest` SSPI package and return whether it exists.

For SASL `DIGEST-MD5`, the function validates that the incoming challenge is non-empty, queries the package for maximum token size, builds an SPN from the service and host, optionally creates a `SEC_WINNT_AUTH_IDENTITY`, acquires outbound credentials, and calls `InitializeSecurityContext`. The returned token is handed out through `bufref`, and temporary credentials/context state is cleaned immediately.

For HTTP Digest, the flow is more stateful. `Curl_auth_decode_digest_http_message` stores the raw challenge string and, if a prior challenge exists, checks whether the new one merely marks the nonce stale or instead indicates a bad-credential retry. `Curl_auth_create_digest_http_message` first tries to reuse `digest->http_context` via `MakeSignature`, with the request method and URI passed as package parameters. If the cached identity differs from the current username/password or the signature attempt fails, the code discards the old context, rebuilds identity and realm mapping, acquires credentials, and establishes a new HTTP-style context with the stored challenge. The final wire token is copied into a newly allocated response buffer.

## Dependencies
- `vauth/vauth.h` for auth interfaces and `struct digestdata` declaration.
- `vauth/digest.h` for the shared `Curl_auth_digest_get_pair` parser and buffer limits.
- `curlx/multibyte.h` for UTF-8 to `TCHAR` conversion.
- `curlx/strdup.h`, `strcase.h`, and `strerror.h` for utility support.
- Windows SSPI entry points exposed via `Curl_pSecFn`, `CredHandle`, `CtxtHandle`, and `SEC_WINNT_AUTH_IDENTITY`.

## Integration Points
- The shared parser from `digest.c` is reused to inspect `realm` and `stale` directives.
- `Curl_auth_build_spn` from `vauth.c` supplies the service principal name for SASL Digest.
- The HTTP auth stack can retain `struct digestdata` between requests so `http_context` survives multiple requests and reduces renegotiation cost.
- Cleanup semantics match the generic Digest interface in `vauth.h`, allowing higher layers to treat SSPI and non-SSPI Digest similarly.

## Risks
- HTTP Digest correctness depends on SSPI package behavior rather than libcurl's own RFC 7616 implementation, so platform behavior may differ from the software path.
- `digest->http_context` caches both server challenge state and the username/password snapshot; callers that switch credentials mid-connection rely on the comparison logic to invalidate the cache correctly.
- `Curl_override_sspi_http_realm` can rewrite the Windows identity domain from server input, which is useful for interoperability but makes server-provided realm data security-sensitive.
- The code treats a second non-stale challenge as login denial, so broken servers that resend challenges unnecessarily can abort authentication.

## Test and Build Signals
- Entire file is compiled only when `USE_WINDOWS_SSPI` is enabled and `CURL_DISABLE_DIGEST_AUTH` is not.
- Rich runtime signals exist through `CURLE_AUTH_ERROR`, `CURLE_LOGIN_DENIED`, `CURLE_BAD_CONTENT_ENCODING`, and `CURLE_OUT_OF_MEMORY`, plus verbose logging on SSPI failures.
- Context reuse through `MakeSignature` is a notable behavioral branch that higher-level tests should exercise separately from first-use context creation.
