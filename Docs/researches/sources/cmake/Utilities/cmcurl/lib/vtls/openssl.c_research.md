# Research: sources/cmake/Utilities/cmcurl/lib/vtls/openssl.c

## Purpose
This file implements the cmcurl OpenSSL-based VTLS backend. It owns OpenSSL global init/cleanup, per-connection `SSL_CTX` and `SSL` setup, the nonblocking TLS handshake state machine, encrypted send/receive paths, certificate validation and reporting, session reuse, optional early data, OCSP status handling, ECH configuration, channel binding extraction, and backend registration through `Curl_ssl_openssl`.

## Important APIs/data structures
- `struct ossl_ctx` is the backend state carried in `connssl->backend`. It stores `SSL_CTX *ssl_ctx`, `SSL *ssl`, the custom `BIO_METHOD`, the last lower-layer I/O result, blocked write length for retry semantics, and state bits such as `x509_store_setup`, `store_is_empty`, and `reused_session`.
- `Curl_ossl_ctx_init()` is the central context builder. It seeds entropy, chooses the OpenSSL method based on transport and requested TLS versions, creates `SSL_CTX`, applies context options, cipher lists, client certificates, curves, signature algorithms, callback hooks, session cache callbacks, and finally allocates/configures the `SSL` handle.
- `Curl_ssl_setup_x509_store()` and helpers around it populate or reuse the `X509_STORE`. The logic can reuse a cached CA store when peer verification is on and the trust source is cache-safe.
- `ossl_connect()`, `ossl_connect_step1()`, `ossl_connect_step2()`, and `ossl_connect_step3()` form the handshake state machine. Step 1 builds the backend and attaches custom BIOs to the filter chain. Step 2 drives `SSL_connect()` with nonblocking retry handling. Step 3 verifies the peer certificate and clears bad cached sessions on failure.
- `Curl_ossl_check_peer_cert()` encapsulates post-handshake certificate processing: certificate info extraction, verbose logging, hostname verification, OpenSSL verification result inspection, optional Apple SecTrust fallback, OCSP stapling verification, issuer certificate checks, and pinned-public-key enforcement.
- `ossl_send()` and `ossl_recv()` are the data-plane entry points. They translate OpenSSL `SSL_write`/`SSL_read` behavior into curl `CURLcode` results and propagate `connssl->io_need` for poll integration.
- `ossl_shutdown()`, `ossl_close()`, and `ossl_close_all()` manage connection teardown and per-handle/global OpenSSL resources.
- `Curl_ssl_openssl` exports capability flags such as CA path/blob support, certinfo, pinned public key, SSL context callback support, ECH, CA caching, issuer cert checks, curves, CRL files, and channel binding retrieval.

## Control flow
`ossl_init()` runs OpenSSL global initialization and opens the keylog stream when needed. For a connection, `ossl_connect()` advances `ssl_connect_1 -> ssl_connect_2 -> ssl_connect_3 -> ssl_connect_done`. In step 1, `Curl_ossl_ctx_init()` constructs `SSL_CTX`/`SSL`, configures SNI, ALPN, ECH, session reuse, and wraps the next connection filter in a custom BIO so OpenSSL reads and writes through curl’s filter chain.

In step 2, `SSL_connect()` is called repeatedly. `SSL_ERROR_WANT_READ`, `SSL_ERROR_WANT_WRITE`, async, and retry-verify cases are surfaced as `CURLE_AGAIN` with `connssl->io_need` set appropriately. After the ClientHello is sent, the file lazily prepares the X509 store so server certificate verification has the needed trust anchors. Successful handshakes log negotiated TLS parameters and ALPN, while failures classify certificate verification, ECH-required, client-certificate, and generic connect errors with OpenSSL queue details.

Step 3 runs `Curl_ossl_check_peer_cert()`. That function optionally extracts the cert chain for `certinfo`, obtains the peer leaf certificate, performs hostname verification if requested, records OpenSSL’s verify result, optionally delegates verification to Apple SecTrust when configured for native CA use, optionally checks stapled OCSP, validates an explicit issuer certificate, and checks pinned public keys. If verification fails, the backend removes cached sessions for the peer. Once complete, send/recv move to `ossl_send()` and `ossl_recv()`, which preserve OpenSSL retry invariants such as resubmitting blocked writes with the same byte count. Shutdown first tries to observe or emit `close_notify`, then drains inbound shutdown traffic until complete or ignorable peer closure.

## Dependencies
- OpenSSL headers and APIs dominate the file: `SSL_CTX`, `SSL`, `BIO`, `X509`, OCSP, providers, engines, random, digest, and version APIs.
- Curl VTLS/core integration comes through `urldata.h`, `vtls/vtls.h`, `vtls/vtls_int.h`, `vtls/vtls_scache.h`, `connect.h`, `cf-dns.h`, `multiif.h`, `transfer.h`, and tracing/logging helpers.
- Feature-specific dependencies include `vtls/keylog.h` for secret logging, `vtls/apple.h` for native trust integration, `httpsrr.h` for HTTPS RR / ECH inputs, `curlx/base64.h` for some ECH handling, and various `curlx/*` helpers for strings and errors.
- Compile-time behavior changes substantially with macros such as `USE_OPENSSL`, `USE_WIN32_CRYPTO`, `OPENSSL_HAS_PROVIDERS`, `USE_OPENSSL_ENGINE`, `HAVE_SSL_SET1_ECH_CONFIG_LIST`, `HAVE_OPENSSL_EARLYDATA`, `OPENSSL_NO_OCSP`, `USE_APPLE_SECTRUST`, `HAVE_BORINGSSL_LIKE`, and `HAVE_OPENSSL3`.

## Integration points
- Registered backend: `Curl_ssl_openssl` is the integration contract consumed by the generic VTLS layer.
- Shared helpers exported for sibling code: `Curl_ossl_ctx_init()`, `Curl_ssl_setup_x509_store()`, `Curl_ossl_add_session()`, `Curl_ossl_check_peer_cert()`, `Curl_ossl_need_httpsrr()`, `Curl_ossl_report_handshake()`, and `Curl_ossl_version()`.
- Session cache integration flows through `Curl_ssl_scache_take/return/remove_all` and the OpenSSL new-session callback.
- DNS HTTPS resource record integration is required when ECH depends on HTTPS RR data.
- User callback integration exists through `data->set.ssl.fsslctx`, which can modify `SSL_CTX` after the file completes baseline setup.
- Lower-level transport integration is encapsulated in the custom BIO implementation, which redirects OpenSSL socket I/O into curl connection filters.

## Risks
- The file is highly macro-gated, so behavior differs materially across OpenSSL, LibreSSL, BoringSSL-like, AWS-LC, Apple SecTrust, provider, engine, OCSP, ECH, and early-data builds. Unsupported combinations can regress silently if not exercised.
- Nonblocking write retry semantics are fragile: `blocked_ssl_write_len` must preserve the original byte count or OpenSSL can mis-handle resumed writes.
- Verification flow is intentionally split between OpenSSL’s permissive `SSL_VERIFY_NONE` handshake mode and explicit post-handshake checks. Any missed post-check path could weaken verification.
- Session reuse and early data are tightly coupled to verification state, ALPN restriction, and transport mode. A logic error here can misapply cached sessions or send early data under the wrong protocol assumptions.
- X509 store caching is correctness-sensitive because it reuses trust material only under specific conditions; wrong cache criteria could mix incompatible trust sources.
- ECH handling has several fallbacks and hard-fail modes; missing HTTPS RR data or backend support changes connect behavior significantly.

## Test/build signals
- Build signals are encoded in the large set of compile-time feature guards. Successful builds depend on matching OpenSSL-family capabilities to the code paths enabled by configure-time macros.
- Runtime signals are verbose `infof`/`failf`/`CURL_TRC_CF` traces for ALPN offers, handshake completion, OpenSSL verify results, ECH status, certificate details, shutdown progress, and send/recv retry states.
- The backend advertises supported features through `Curl_ssl_openssl.supports`; mismatches between that bitmask and compiled functionality would be a concrete integration warning.
- Useful high-risk test areas suggested by this file are: nonblocking handshake retries, session reuse, early data, CA cache reuse, custom `fsslctx` callbacks, issuer/pinned-key failures, OCSP verification, ECH with HTTPS RR and command-line config, and shutdown behavior when peers omit `close_notify`.
