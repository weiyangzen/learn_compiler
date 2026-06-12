# Research: sources/cmake/Utilities/cmcurl/lib/md4.c

## Purpose
`md4.c` provides the MD4 digest function used by curl's NTLM core when MD4 support is needed. It selects an implementation from available crypto backends, and falls back to a bundled software implementation when necessary.

## Important APIs and Data Structures
- `Curl_md4it()` is the exported one-shot API. It hashes an input buffer into a caller-supplied output buffer.
- Backend-local `my_md4_ctx`, `my_md4_init()`, `my_md4_update()`, and `my_md4_final()` abstract the chosen crypto provider.
- In the fallback path, `struct md4_ctx` stores bit counters, chaining state, a 64-byte input buffer, and a 16-word block scratch area.
- The fallback core uses `my_md4_body()` plus `MD4_F`, `MD4_G`, `MD4_H`, `MD4_STEP`, `MD4_SET`, and `MD4_GET`.

## Control Flow
- The file compiles only under `USE_CURL_NTLM_CORE`.
- Preprocessor selection picks OpenSSL, wolfSSL, CommonCrypto, Win32 Crypto, GnuTLS/nettle, or the bundled implementation.
- The bundled implementation follows the classic MD4 flow: initialize chaining state, accumulate input in 64-byte blocks, transform full blocks with `my_md4_body()`, then pad and emit a 16-byte digest in little-endian order.
- `Curl_md4it()` is a thin wrapper that initializes the chosen context, feeds the entire input, finalizes the digest, and maps backend init failure to `CURLE_FAILED_INIT`.

## Dependencies
- Backend selection depends on `curl_md4.h` plus crypto-library headers such as OpenSSL, wolfSSL, CommonCrypto, Win32 CryptoAPI, or nettle.
- The fallback implementation uses curl helpers like `curlx_ultouc()` and `curlx_uztoui()`.

## Integration Points
- The file is an internal crypto service for NTLM code paths rather than a standalone protocol module.
- Because `Curl_md4it()` is one-shot, callers do not manage incremental MD4 context directly through this file.

## Risks
- MD4 is cryptographically obsolete; its presence is compatibility-driven, not security-forward.
- Behavior varies by crypto backend, and some backends explicitly disable or deprecate MD4, so feature availability is fragile.
- The bundled implementation must preserve exact byte-order and padding semantics; any divergence breaks NTLM interoperability.

## Test/Build Signals
- The entire file disappears when `USE_CURL_NTLM_CORE` is not defined.
- Backend-specific macros such as `USE_OPENSSL`, `OPENSSL_NO_MD4`, `USE_WOLFSSL`, `NO_MD4`, `USE_WIN32_CRYPTO`, and `USE_GNUTLS` are build-shaping signals.
- The existence of `Curl_md4it()` is the main functional signal; no explicit in-file unit test annotation is present.
