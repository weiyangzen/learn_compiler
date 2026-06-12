# Research: sources/cmake/Utilities/cmcurl/lib/vtls/wolfssl.c

## Purpose
This file is curl's wolfSSL TLS backend implementation. It adapts curl's generic vtls contract to wolfSSL for connection setup, handshake progression, session reuse, certificate store setup, pinned key verification, encrypted send/recv, shutdown, randomness, hashing, and backend capability registration.

## Important APIs/data structures
The core backend state is `struct wssl_ctx`, defined in `wolfssl.h`, holding `WOLFSSL_CTX`, `WOLFSSL`, the last I/O and handshake results, a blocked-send length workaround, and state bits for X.509 store initialization and shutdown.

Major exported entry points in this file are:

- `Curl_wssl_ctx_init`
- `Curl_wssl_need_httpsrr`
- `Curl_wssl_setup_x509_store`
- `Curl_wssl_verify_pinned`
- `Curl_wssl_cache_session`
- `Curl_wssl_report_handshake`
- `Curl_wssl_version`
- `Curl_ssl_wolfssl` backend vtable

Key internal helpers include:

- BIO bridge functions `wssl_bio_cf_*`
- session reuse/cache helpers `wssl_setup_session`, `wssl_vtls_new_session_cb`
- CA store helpers `wssl_populate_x509_store`, `wssl_get_cached_x509_store`, `wssl_set_cached_x509_store`
- configuration helpers `ssl_version`, `wssl_init_ciphers`, `wssl_init_curves`, `wssl_client_cert`
- handshake/send/recv/shutdown paths `wssl_connect_step1`, `wssl_handshake`, `wssl_send`, `wssl_recv`, `wssl_shutdown`

The file also contains optional TLS key logging, ECH setup, ALPN, early data, and PQ/Kyber group handling behind build flags.

## Control flow
Initialization starts in `wssl_init`, which calls `wolfSSL_Init` and optionally builds custom BIO methods so curl connection filters can act as wolfSSL transport.

Per-connection setup begins in `Curl_wssl_ctx_init`:

1. Build `WOLFSSL_CTX`.
2. Apply TLS version bounds.
3. Configure cipher suites, groups, client certs, verification mode, SNI, and optional callbacks.
4. Optionally set up the X.509 store before user SSL-CTX callbacks.
5. Create the live `WOLFSSL` handle with `wssl_init_ssl_handle`.
6. Attempt session reuse from curl's shared session cache.
7. Configure ALPN, key logging, secure renegotiation, QUIC, PQ KEM, and optional ECH.

Handshake progression is stateful in `wssl_connect`:

1. `ssl_connect_1` runs `wssl_connect_step1`, including deferred ECH waiting on HTTPS RR if necessary.
2. `ssl_connect_2` runs `wssl_handshake`, which calls `wolfSSL_connect`, lazily prepares the X.509 store after ClientHello if still needed, translates WANT_READ/WANT_WRITE into curl polling needs, and maps wolfSSL verification failures into curl errors.
3. `ssl_connect_3` performs pinned public key verification, extracts ALPN, finalizes early-data state, and marks the connection complete.

Data plane flow uses `wssl_send` and `wssl_recv`, which wrap `wolfSSL_write` and `wolfSSL_read` and translate backend or transport-layer retry conditions into `CURLE_AGAIN`.

Shutdown uses `wssl_shutdown`, which coordinates close-notify behavior, handles partially sent shutdown records, and works around wolfSSL shutdown retransmission quirks tracked in `io_send_blocked_len`.

## Dependencies
This file is compiled only with `USE_WOLFSSL` and hard-requires wolfSSL 5.0.0+, with a stricter minimum when `OPENSSL_COEXIST` is enabled.

It depends heavily on curl vtls and connection infrastructure:

- `vtls/vtls.h` and `vtls/vtls_int.h`
- `vtls/vtls_scache.h`
- `vtls/x509asn1.h`
- `connect.h`, `progress.h`, `cf-dns.h`, `httpsrr.h`
- `curl_trc.h`, `keylog.h`, `urldata.h`

External library dependencies include wolfSSL headers for core TLS, errors, optional ALPN, ECH, QUIC, key logging, certificate store, and RNG/hash APIs.

## Integration points
The strongest integration is with curl's vtls abstraction via the `Curl_ssl_wolfssl` vtable. Everything above this layer should use the generic SSL backend interface rather than call functions here directly.

The file integrates with:

- session cache/export infrastructure through `vtls_scache.h`
- ASN.1 parsing utilities through `Curl_parseX509` for pinned key extraction
- curl connection filters through a custom BIO bridge when available
- multi-handle protocol metadata for shared CA store caching
- HTTPS RR resolution when ECH is enabled
- ALPN negotiation and optional QUIC transport behavior

## Risks
This file is heavily feature-flagged. Behavior changes materially depending on `OPENSSL_EXTRA`, `HAVE_EX_DATA`, `USE_BIO_CHAIN`, `WOLFSSL_TLS13`, `WOLFSSL_EARLY_DATA`, `HAVE_WOLFSSL_CTX_GENERATEECHCONFIG`, `WOLFSSL_HAVE_KYBER`, and `NO_FILESYSTEM`. That increases configuration-specific bug risk.

The custom BIO layer is correctness-critical. It translates curl filter semantics into wolfSSL transport callbacks and carries a documented workaround for a wolfSSL shutdown bug. Regressions there would surface as stalled handshakes or corrupted shutdown behavior.

Session reuse is permissive but ALPN-aware. Reusing serialized sessions across mismatched backend versions, ALPN sets, or QUIC settings would be dangerous if the cache key is not specific enough.

CA store caching is shared through `multi->proto_hash` and keyed mainly by `CAfile` plus timeout criteria. Non-file trust sources intentionally bypass sharing; extending those rules incorrectly could cross-contaminate trust configuration.

Pinned public key verification depends on `KEEP_PEER_CERT` support and local ASN.1 parsing. If wolfSSL build options remove peer cert retention, pinning falls back to `CURLE_NOT_BUILT_IN`.

Hostname verification is split: DNS names use wolfSSL domain checking, while IP literals require a post-handshake explicit `wolfSSL_X509_check_ip_asc` path. That split is easy to break.

## Test/build signals
Build-time signals are strong:

- `#error` guards enforce minimum wolfSSL versions.
- Numerous `#ifdef` blocks advertise optional capability coverage.
- The backend capability bitmask in `Curl_ssl_wolfssl` documents supported features for a given build.

Runtime observability is good through `CURL_TRC_CF`, `infof`, and `failf`.

There are no inline unit tests in this file, but it contains several debug-only or observability hooks:

- `CURL_WS_FORCE_ZERO_MASK` does not apply here, but this file has its own debug/trace-rich paths.
- TLS key logging support is available with `OPENSSL_EXTRA`.
- ECH and early-data state changes are explicitly traced.

Because this backend is conditionally compiled, successful build and integration testing across multiple wolfSSL feature matrices is the main validation signal.
