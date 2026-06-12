# Research: sources/cmake/Utilities/cmcurl/lib/vtls/openssl.h

## Purpose
This header exposes the public OpenSSL VTLS surface needed by the rest of cmcurl. It declares backend capability/version helpers, the OpenSSL connection state structure, callback typedefs for context setup and session reuse, selected peer-verification and trust-store helpers, and the exported `Curl_ssl_openssl` backend descriptor.

## Important APIs/data structures
- `struct ossl_ctx` is the main per-connection OpenSSL backend state. It contains `SSL_CTX *ssl_ctx`, `SSL *ssl`, `BIO_METHOD *bio_method`, `CURLcode io_result`, `blocked_ssl_write_len`, an optional `keylog_done` flag for older keylog paths, and bitfields tracking X509 store setup, empty store state, and session reuse.
- `size_t Curl_ossl_version(char *buffer, size_t size)` exposes backend version formatting.
- `Curl_ossl_ctx_setup_cb`, `Curl_ossl_new_session_cb`, and `Curl_ossl_init_session_reuse_cb` define extension points used while constructing an OpenSSL connection and deciding whether session reuse should enable early data or alter ALPN.
- `Curl_ossl_ctx_init()` is the primary constructor for `struct ossl_ctx`; its parameters show that initialization depends on a cfilter, easy handle, peer metadata, requested ALPN set, optional caller setup callback, optional new-session callback, caller-owned SSL app data, and optional session-reuse policy callback.
- `Curl_ossl_need_httpsrr()` exposes whether OpenSSL ECH configuration needs HTTPS RR inputs before connecting.
- `Curl_ssl_setup_x509_store()`, `Curl_ossl_ctx_configure()`, `Curl_ossl_add_session()`, `Curl_ossl_check_peer_cert()`, and `Curl_ossl_report_handshake()` are helper entry points other VTLS code can call without depending on `openssl.c` internals.
- `extern const struct Curl_ssl Curl_ssl_openssl` is the backend registration object consumed by generic VTLS dispatch.

## Control flow
The header itself contains no executable flow, but it defines the orchestration boundary. A caller allocates backend storage sized for `struct ossl_ctx`, then drives `Curl_ossl_ctx_init()` to create and configure `SSL_CTX`/`SSL`. During that flow, caller-provided callbacks can customize setup and respond to new or reused sessions. After handshake completion, callers can use `Curl_ossl_check_peer_cert()` and `Curl_ossl_report_handshake()` to finalize verification and diagnostics. The backend descriptor `Curl_ssl_openssl` then connects these operations to the generic SSL backend vtable.

## Dependencies
- The header depends on `curl_setup.h` for build configuration and `urldata.h` for core curl type declarations.
- It includes OpenSSL headers `openssl/opensslv.h`, `openssl/ossl_typ.h`, and `openssl/ssl.h`.
- When `USE_WIN32_CRYPTO` is enabled, it also includes `wincrypt.h` and immediately undefines several Windows macros that would collide with OpenSSL type names. That compatibility workaround is a key build dependency.
- Feature macros defined here, including `HAVE_OPENSSL3`, `HAVE_BORINGSSL_LIKE`, `HAVE_KEYLOG_UPSTREAM`, `HAVE_KEYLOG_CALLBACK`, and `HAVE_OPENSSL_EARLYDATA`, shape which fields and code paths are available to the implementation.

## Integration points
- `vtls.c`, `openssl.c`, and `ngtcp2.c` are called out in comments as intended consumers.
- The callback typedefs are the main integration hooks for code that wants to inject `SSL_CTX` setup, observe new sessions, or constrain session reuse behavior.
- The trust-store and peer-cert helper declarations expose reusable OpenSSL logic to other transport layers that build on this backend rather than reimplementing verification.
- `Curl_ssl_openssl` is the formal integration point into curl’s pluggable SSL backend architecture.

## Risks
- This header encodes portability workarounds and feature detection. If a build includes Windows crypto headers before OpenSSL without these `#undef` fixes in the right compilation unit, OpenSSL type resolution can break.
- `struct ossl_ctx` layout changes are ABI-sensitive within the project because the backend vtable advertises `sizeof(struct ossl_ctx)` to allocate backend storage.
- The callback signatures expose internal types such as `struct Curl_cfilter`, `struct ssl_peer`, `struct alpn_spec`, and `struct Curl_ssl_session`; changes in those contracts must stay synchronized with the implementation.
- Macro-derived feature flags can misrepresent backend capabilities if configure checks drift from the actual linked OpenSSL variant.

## Test/build signals
- The strongest build signals are successful preprocessing and compilation across OpenSSL 1.1.1+, OpenSSL 3.x, BoringSSL-like, AWS-LC, LibreSSL, and Windows-crypto-enabled configurations.
- The presence or absence of fields like `keylog_done` and feature macros such as `HAVE_OPENSSL_EARLYDATA` indicate which runtime behaviors the implementation should support.
- Integration tests that instantiate `Curl_ssl_openssl`, allocate backend storage using the exported size, and exercise callback wiring would validate that this header stays in sync with `openssl.c`.
