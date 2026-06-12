# Research: sources/cmake/Utilities/cmcurl/lib/vauth/vauth.h

## Purpose
This header is the central interface contract for libcurl's authentication backends. It declares shared helper APIs, publishes the backend-specific connection state structs that are visible at this layer, and ties feature-specific code to compile-time configuration macros.

## Important APIs and Data Structures
- Shared helpers:
  - `Curl_auth_allowed_to_host`
  - `Curl_auth_build_spn`
  - `Curl_auth_user_contains_domain`
  - cleartext/SASL helpers for PLAIN, LOGIN, EXTERNAL, CRAM-MD5, OAuth, and XOAuth.
- Digest interface:
  - `Curl_auth_is_digest_supported`
  - `Curl_auth_create_digest_md5_message`
  - `Curl_auth_decode_digest_http_message`
  - `Curl_auth_create_digest_http_message`
  - `Curl_auth_digest_cleanup`
  - `struct digestdata` is only forward-declared here, so its full layout is intentionally hidden from this header.
- GSASL state:
  - `struct gsasldata { Gsasl *ctx; Gsasl_session *client; }`
  - helpers for support probing, start, token stepping, and cleanup.
- NTLM state:
  - `struct ntlmdata` has two different layouts depending on SSPI usage.
  - Non-SSPI fields are `flags`, `nonce[8]`, `target_info_len`, `target_info`.
  - SSPI fields include security handles, identity state, token buffers, SPN, and optional Schannel endpoint bindings.
- Kerberos/GSSAPI state:
  - `struct kerberos5data` also has split layouts for GSS-API versus SSPI backends.
- SPNEGO state:
  - `struct negotiatedata` captures backend-specific token/context fields plus auth-persistence flags shared by higher layers.
- Metadata keys:
  - `CURL_META_GSASL_CONN`, `CURL_META_NTLM_CONN`, `CURL_META_NTLM_PROXY_CONN`, `CURL_META_KRB5_CONN`, `CURL_META_NEGO_CONN`, `CURL_META_NEGO_PROXY_CONN`.

## Control Flow
As a header, it has no runtime control flow, but it defines the expected lifecycle shape for every backend: acquire or allocate state, generate or decode tokens through the `Curl_auth_*` functions, and call the matching cleanup routine when finished. The macro-based fallback stubs such as `#define Curl_auth_is_digest_supported() FALSE` also define how higher layers behave when a feature is compiled out.

## Dependencies
- Includes `curl_setup.h`, `bufref.h`, `curlx/dynbuf.h`, and `urldata.h`.
- Conditionally includes `curl_sspi.h` and `gsasl.h`.
- Uses many compile-time feature macros: `CURL_DISABLE_DIGEST_AUTH`, `USE_NTLM`, `USE_SPNEGO`, `USE_GSASL`, `USE_WINDOWS_SSPI`, `USE_KERBEROS5`, and `HAVE_GSSAPI`.

## Integration Points
- Every listed source file in `lib/vauth/` includes this header directly.
- Connection metadata keys exposed here are consumed by `vauth.c`.
- `version.c` feature reporting mirrors many of the capability macros surfaced here, so runtime version output reflects which parts of this header are active.

## Risks
- This header encodes significant conditional ABI shape. Build mismatches across translation units would be dangerous because structs like `ntlmdata`, `kerberos5data`, and `negotiatedata` change layout with feature macros.
- `struct digestdata` is intentionally opaque here, which is good for encapsulation but means callers must honor lifecycle APIs instead of reaching into fields directly.
- The metadata key string `CURL_META_NTLM_CONN` is spelled `"ntml"` in this header; the code is internally consistent, but the typo is easy to propagate if other code hard-codes the key.

## Test and Build Signals
- This header is the compile-time feature matrix for auth support, so broad build-configuration coverage is important.
- The presence of fallback macros returning `FALSE` or no-op cleanup calls shows that higher layers are expected to compile cleanly even when entire auth families are absent.
