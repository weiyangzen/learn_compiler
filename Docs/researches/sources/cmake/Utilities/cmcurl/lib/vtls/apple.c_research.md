# Research: sources/cmake/Utilities/cmcurl/lib/vtls/apple.c

## Purpose

This file implements certificate-chain verification through Apple's Security framework for cmcurl builds that use `USE_APPLE_SECTRUST`. It converts the peer's presented DER certificates into `SecCertificate` objects, constructs a `SecTrust` evaluation context with hostname and revocation policy, optionally feeds stapled OCSP data, and maps Apple trust results back into libcurl `CURLcode` outcomes.

## Important APIs and Data Structures

- `Curl_vtls_apple_verify()` is the only exported function in this file. It is the bridge between libcurl's TLS/cfilter world and Apple SecTrust evaluation.
- `Curl_vtls_get_cert_der` is the callback type used to fetch the DER bytes for each certificate in the peer chain. The verifier stays backend-neutral by depending on this callback instead of directly inspecting a TLS backend's native certificate objects.
- Core Apple Security framework types used here are `SecPolicyRef`, `SecTrustRef`, `SecCertificateRef`, `CFMutableArrayRef`, `CFStringRef`, `CFDataRef`, and `CFErrorRef`.
- `Curl_ssl_cf_get_primary_config()` and `Curl_ssl_cf_get_config()` provide libcurl-side policy inputs such as `verifyhost` and `no_revoke`.
- Compile-time feature macros `SUPPORTS_SecTrustEvaluateWithError`, `REQUIRES_SecTrustEvaluateWithError`, and `SUPPORTS_SecOCSP` select API variants based on SDK and deployment-target availability.

## Control Flow

1. `Curl_vtls_apple_verify()` loads the active SSL config from the cfilter and conditionally creates a hostname `CFStringRef` from `peer->sni` or `peer->hostname` when host verification is enabled.
2. It builds a mutable `policies` array containing the mandatory SSL policy from `SecPolicyCreateSSL(true, host_str)`.
3. If revocation checks are allowed and the platform supports them, it may add a revocation policy from `SecPolicyCreateRevocation(kSecRevocationUseAnyAvailableMethod)`.
4. It allocates a certificate array and, for each peer certificate, calls `der_cb()` to obtain DER bytes, wraps them in `CFData`, creates a `SecCertificate`, and appends it to the chain array.
5. It creates a `SecTrust` object from the certificate chain and policies. If stapled OCSP data is available and supported, it injects it with `SecTrustSetOCSPResponse()`.
6. Verification then branches by platform capability:
   - Preferred path: `SecTrustEvaluateWithError()`, with optional logging of the `CFError` code and description.
   - Fallback path: legacy `SecTrustEvaluate()` and explicit acceptance only for `kSecTrustResultUnspecified` or `kSecTrustResultProceed`.
7. All CoreFoundation and Security objects are released in the `out:` cleanup block before returning `CURLE_OK`, `CURLE_OUT_OF_MEMORY`, or `CURLE_PEER_FAILED_VERIFICATION`.

## Dependencies

- Compiled only under `USE_APPLE_SECTRUST`.
- Depends on libcurl internal TLS/cfilter headers: `urldata.h`, `cfilters.h`, `vtls/vtls.h`, and `vtls/apple.h`.
- Requires Apple's `<Security/Security.h>` framework plus CoreFoundation object management.
- Relies on the calling TLS backend to provide peer certificate DER data through the `der_cb` callback and optional stapled OCSP bytes.

## Integration Points

- This file is backend-neutral within libcurl's VTLS layer: it does not own the TLS handshake, only the chain-verification step. The actual TLS backend supplies certificates via `Curl_vtls_get_cert_der`.
- It integrates with libcurl's cfilter-based TLS stack through `Curl_ssl_cf_get_primary_config()` and `Curl_ssl_cf_get_config()`, so certificate validation honors libcurl's generic `verifyhost` and revocation options.
- It reports verification failures through `failf()` and informational SecTrust details through `infof()`, matching libcurl's normal diagnostics path.
- OCSP handling is an integration point with TLS backends that can expose stapled status responses to higher layers.

## Risks

- The implementation sits at the boundary between libcurl's policy model and Apple's evolving trust APIs. Availability macros and deployment-target branches must stay correct across SDK updates.
- Revocation behavior is intentionally conservative: the code avoids requiring a positive non-revocation proof by default. That tradeoff is pragmatic but can surprise users expecting hard-fail revocation semantics.
- The function allocates and releases many CF objects along multiple error paths; a missed release or wrong ownership assumption would leak framework objects.
- Trust success criteria differ between the modern and legacy APIs. Future Apple API behavior changes could alter the meaning of accepted trust results.

## Test and Build Signals

- Build-time feature selection is explicit through `USE_APPLE_SECTRUST` plus the `SUPPORTS_*` / `REQUIRES_*` macros for API availability.
- Verification failures generate distinct libcurl diagnostics such as `failed to create validation trust`, `failed to set OCSP response`, and `Apple SecTrust verification failed`.
- On platforms using `SecTrustEvaluateWithError()`, verbose logs include the SecTrust failure code and optional description, which is the best runtime signal for root-cause analysis.
- Success is binary and direct: the function returns `CURLE_OK` only when Apple trust evaluation accepts the certificate chain under the configured policies.
