# Research: sources/cmake/Utilities/cmcurl/lib/vtls/mbedtls.c

## Purpose
This file implements libcurl's mbedTLS backend for the `vtls` layer. It is responsible for mbedTLS global init and RNG setup, certificate/key/CRL loading, TLS configuration, handshake state management, session reuse, ALPN, pinned public key verification, encrypted send/receive, orderly shutdown, utility hashing/random hooks, and backend registration through `Curl_ssl_mbedtls`.

## Important APIs/Data Structures
- `struct mbed_ssl_backend_data`: per-connection state containing:
  - `mbedtls_ssl_context ssl`
  - certificate, CRL, private key, and config objects
  - optional ALPN protocol array
  - dynamically allocated cipher suite list
  - blocked-send bookkeeping and lifecycle bits
- `struct rng_context_t` for pre-4.0 mbedTLS RNG state.
- Transport adapters:
  - `mbedtls_bio_cf_write()`
  - `mbedtls_bio_cf_read()`
- Configuration and asset loading:
  - `mbed_set_ssl_version_min_max()`
  - `mbed_set_selected_ciphers()`
  - `mbed_load_cacert()`
  - `mbed_load_clicert()`
  - `mbed_load_privkey()`
  - `mbed_load_crl()`
  - `mbed_configure_ssl()`
- Handshake/session flow:
  - `mbed_connect_step1()`
  - `mbed_connect_step2()`
  - `mbed_new_session()`
  - `mbedtls_connect()`
- Verification/reporting helpers:
  - `mbed_verify_cb()`
  - `mbed_dump_cert_info()`
  - `mbed_extract_certinfo()`
- I/O and lifecycle:
  - `mbed_send()`, `mbed_recv()`
  - `mbedtls_shutdown()`, `mbedtls_close()`
  - `mbedtls_init()`, `mbedtls_cleanup()`
- Backend vtable: `const struct Curl_ssl Curl_ssl_mbedtls`.

## Control Flow
Global startup begins in `mbedtls_init()`. It initializes PSA crypto for all supported versions and, on mbedTLS 3.x, seeds a process-global CTR-DRBG backed by entropy. Cleanup frees PSA state and, for 3.x, the DRBG and entropy contexts.

Per-connection handshake begins in `mbedtls_connect()`. On `ssl_connect_1`, `mbed_connect_step1()` loads CA certificates, client certificates, private keys, and CRLs, then builds the `mbedtls_ssl_config` in `mbed_configure_ssl()`. That configuration routine applies secure defaults, enables verification callbacks, sets protocol version bounds, installs RNG, configures BIO callbacks, selects cipher suites, disables session tickets for the current session configuration, attempts to restore a cached session from libcurl's SSL session cache, binds CA chain and client cert/key material, sets SNI/hostname verification target, configures ALPN, and finally offers a backend-specific `fsslctx` callback hook.

On `ssl_connect_2`, `mbed_connect_step2()` drives `mbedtls_ssl_handshake()`. It maps `WANT_READ` and `WANT_WRITE` into libcurl I/O-needs, fails fast on certificate verification failure, and otherwise logs the negotiated version and cipher suite. After handshake success it optionally enforces pinned public key validation by extracting the peer public key in DER form, and it records negotiated ALPN if enabled. The state then advances to `ssl_connect_3`.

On `ssl_connect_3`, `mbedtls_connect()` serializes a resumable session with `mbed_new_session()` for TLS 1.2 and lower. For TLS 1.3, the receive path handles session-ticket-driven cache updates. Once complete, the function marks the TLS state as `ssl_connection_complete`.

Certificate verification is centered in `mbed_verify_cb()`. mbedTLS always performs its own certificate checks, but the callback conditionally clears flags when `verifypeer` or `verifyhost` are disabled, logs certificate details for verbose mode, and extracts certinfo when requested. That means policy relaxation happens by mutating verification flags rather than by switching mbedTLS into a weaker auth mode.

Encrypted writes use `mbed_send()`. A key backend-specific nuance is blocked-write recovery: if a previous `mbedtls_ssl_write()` returned `WANT_READ` or `WANT_WRITE`, the next retry must use the same byte count or data can be lost. The function tracks `send_blocked` and `send_blocked_len` to preserve that contract. Reads use `mbed_recv()`, which maps `WANT_READ`, `WANT_WRITE`, `PEER_CLOSE_NOTIFY`, and session-ticket notifications into libcurl results while opportunistically caching new sessions.

Shutdown runs through `mbedtls_shutdown()`. It sends `close_notify` at most once, then tries to drain the peer's shutdown alert with a bounded read loop. The code contains a TLS 1.3-specific workaround for a case where mbedTLS reports `WANT_READ` spuriously during shutdown.

## Dependencies
- Build-time guard: `USE_MBEDTLS`.
- Hard external dependencies:
  - mbedTLS 3.2.0+ (`#error` below that)
  - PSA crypto configuration and runtime
  - mbedTLS SSL/X.509/net APIs
- Optional/conditional features depend on macros such as:
  - `MBEDTLS_SSL_ALPN`
  - `MBEDTLS_PEM_PARSE_C`
  - `MBEDTLS_FS_IO`
  - `MBEDTLS_X509_CRL_PARSE_C`
  - `MBEDTLS_SSL_PROTO_TLS1_3`
  - `MBEDTLS_SSL_SESSION_TICKETS`
  - `MBEDTLS_PK_WRITE_C`
  - `MBEDTLS_SSL_KEEP_PEER_CERTIFICATE`
- Internal curl dependencies include `vtls/cipher_suite.h`, `vtls/vtls.h`, `vtls/vtls_int.h`, `vtls/vtls_scache.h`, `vtls/x509asn1.h`, `curl_sha256.h`, `connect.h`, `curlx/strdup.h`, and tracing/logging headers.

## Integration Points
- Uses the shared cipher-suite translation layer from `cipher_suite.c` to support OpenSSL/RFC cipher naming for `CURLOPT_SSL_CIPHER_LIST` and TLS 1.3 cipher lists.
- Integrates with libcurl's connection filter chain using custom BIO callbacks over `Curl_conn_cf_send()` and `Curl_conn_cf_recv()`.
- Uses libcurl's SSL session cache for both restoring and serializing mbedTLS sessions.
- Publishes certinfo into curl's certificate metadata structures through `Curl_ssl_init_certinfo()` and `Curl_extract_certinfo()`.
- Exposes a backend-specific SSL context hook (`fsslctx`) so applications can customize the `mbedtls_ssl_config`.
- Registers support flags through `Curl_ssl_mbedtls`, which tells the generic TLS layer what features this backend exposes.

## Risks
- The source is highly sensitive to mbedTLS version and feature macros. Build combinations materially change supported TLS versions, session-ticket behavior, CRL support, filesystem access, and key parsing paths.
- Non-NUL-terminated PEM blobs require explicit copies before parsing. That is handled carefully, but it adds memory pressure and format-sensitive branching.
- The blocked-write workaround in `mbed_send()` is essential for correctness. Any regression there risks data loss or duplicate writes on retry.
- Session reuse depends on serializing/deserializing opaque mbedTLS session state. Failures are logged but not always fatal, so resumption regressions can be subtle.
- Pinned public key support only exists when both peer-certificate retention and public-key DER export are compiled in.
- Verification policy is enforced through the callback by clearing flags rather than disabling mbedTLS verification modes. That is intentional, but easy to misunderstand if modified.

## Test/Build Signals
- Hard build floor: `#error "mbedTLS 3.2.0 or later required"`.
- For mbedTLS 3.x, `MBEDTLS_CTR_DRBG_C` is mandatory or compilation fails.
- ALPN support is only advertised when both `USE_HTTP2` and `MBEDTLS_SSL_ALPN` are present.
- `Curl_ssl_mbedtls` advertises support for CA path, CA blob, certinfo, SSL context callbacks, HTTPS proxy, cipher lists, and conditionally TLS 1.3 cipher suites, pinned public keys, and CRL files.
- TLS 1.3 session ticket behavior is version-gated with an explicit configuration path for mbedTLS 3.6.1 to 3.x before 4.0.
- The source includes detailed `infof`, `failf`, and trace output around handshake, session reuse, and shutdown, providing strong runtime signals for integration testing.
