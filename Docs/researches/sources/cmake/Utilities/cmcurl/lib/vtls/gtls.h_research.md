# Research: sources/cmake/Utilities/cmcurl/lib/vtls/gtls.h

## Purpose
This header defines the public interface between the generic `vtls` layer and the GnuTLS backend implementation in `gtls.c`. It exposes backend-owned state structures, helper callbacks, trust/session helpers, and the final `Curl_ssl_gnutls` backend descriptor.

## Important APIs/Data Structures
- `struct gtls_shared_creds`
  - Holds `gnutls_certificate_credentials_t`.
  - Tracks the CA file path used to build the trust store.
  - Stores creation time and reference count for cacheability.
  - Includes `trust_setup` bit to indicate whether trust anchors/CRLs have been populated.
- `struct gtls_ctx`
  - Owns `gnutls_session_t`.
  - References `gtls_shared_creds`.
  - Optionally stores SRP client credentials.
  - Tracks the last cfilter I/O result and whether shutdown has been sent.
- Callback typedefs:
  - `Curl_gtls_ctx_setup_cb`
  - `Curl_gtls_init_session_reuse_cb`
- Public helpers:
  - `Curl_glts_get_ietf_proto()`
  - `Curl_gtls_shared_creds_create()`, `Curl_gtls_shared_creds_up_ref()`, `Curl_gtls_shared_creds_free()`
  - `Curl_gtls_ctx_init()`
  - `Curl_gtls_client_trust_setup()`
  - `Curl_gtls_verifyserver()`
  - `Curl_gtls_cache_session()`
  - `Curl_gtls_report_handshake()`
  - `Curl_gtls_version()`
- Backend registration object: `extern const struct Curl_ssl Curl_ssl_gnutls`.

## Control Flow
The header itself has no executable flow, but it outlines the intended sequence:
1. Create or reuse `gtls_shared_creds`.
2. Initialize `gtls_ctx` with `Curl_gtls_ctx_init()`.
3. Perform deferred trust population with `Curl_gtls_client_trust_setup()` if needed.
4. Verify the server using `Curl_gtls_verifyserver()`.
5. Cache sessions with `Curl_gtls_cache_session()` and report successful handshakes with `Curl_gtls_report_handshake()`.

The presence of callback typedefs shows that session initialization is intentionally extensible for callers that need backend-specific setup or reuse decisions.

## Dependencies
- Guarded by `USE_GNUTLS`.
- Includes `gnutls/gnutls.h` and `curlx/timeval.h`.
- Forward-declares many curl types rather than including large headers, keeping this interface relatively lightweight.
- Defines `USE_GNUTLS_SRP` only when both the library and curl feature toggles support SRP.

## Integration Points
- `gtls.c` implements every function declared here.
- The generic TLS layer can use `Curl_ssl_gnutls` without depending on GnuTLS internals outside this header.
- Session-cache and ALPN logic plug into `Curl_gtls_ctx_init()` through the callback types.
- `struct gtls_shared_creds` is explicitly designed to participate in multi-handle shared caching via time and CA-file identity.

## Risks
- The header exposes backend data structures rather than treating them as opaque, so internal layout changes can affect any code that allocates or inspects them.
- Reference counting for `gtls_shared_creds` is manual. Misuse by callers would cause leaks or premature frees.
- `trust_setup` and `sent_shutdown` are state bits that must stay consistent with the actual GnuTLS session lifecycle.
- `Curl_gtls_cache_session()` and the reuse callback imply nontrivial ownership rules for session buffers and ALPN state.

## Test/Build Signals
- SRP support is conditionally surfaced only when both `HAVE_GNUTLS_SRP` and `USE_TLS_SRP` are enabled, making that macro a build signal for optional behavior.
- The header exports session cache and verification helpers separately, suggesting they can be exercised by targeted backend tests rather than only through full handshakes.
- Because `Curl_ssl_gnutls` is declared here, successful linkage against the backend is a direct build signal that `gtls.c` compiled and exported the expected vtable.
