# Research: sources/cmake/Utilities/cmcurl/lib/vtls/rustls.c

## Purpose
This file implements the cmcurl rustls VTLS backend. It builds rustls client configurations from curl SSL options, drives a nonblocking TLS handshake over the curl connection-filter chain, handles plaintext/TLS buffering, configures certificate verification and client authentication, supports ALPN, key logging, CRLs, optional ECH, certinfo extraction, shutdown, and registers the backend as `Curl_ssl_rustls`.

## Important APIs/data structures
- `struct rustls_ssl_backend_data` is the backend state stored in `connssl->backend`. It holds the built `rustls_client_config`, the active `rustls_connection`, a `plain_out_buffered` count used to recover from partial TLS writes, and flags for `data_in_pending` and `sent_shutdown`.
- `map_error()` and `rustls_failf()` translate rustls FFI results into curl-facing errors and diagnostics.
- `read_cb()` and `write_cb()` adapt rustls TLS I/O callbacks onto `Curl_conn_cf_recv()` and `Curl_conn_cf_send()` from the next connection filter.
- `tls_recv_more()`, `cr_recv()`, `cr_flush_out()`, and `cr_send()` are the core data-plane helpers. They manage movement between the lower TCP filter, rustls’ TLS buffers, and caller plaintext buffers while preserving nonblocking semantics.
- `init_config_builder()` and its helpers assemble `rustls_client_config_builder` state: cipher suite selection, TLS version constraints, ALPN, file/blob CA trust, platform verifier, CRL loading, key logging, client certificate/key loading, and optional ECH.
- `cr_init_backend()` finalizes the rustls config and creates the `rustls_connection` bound to the peer hostname.
- `cr_connect()` is the handshake driver. It loops until rustls finishes handshaking or the socket would block, then extracts negotiated ALPN and optional certificate info.
- `cr_shutdown()`, `cr_close()`, `cr_version()`, `cr_random()`, and `cr_cleanup()` provide the rest of the backend lifecycle exposed through `Curl_ssl_rustls`.
- `Curl_ssl_rustls` is the backend vtable advertising support for CA blobs, HTTPS proxying, cipher lists, TLS 1.3 cipher suites, certinfo, ECH, and CRL files.

## Control flow
Connection setup starts in `cr_connect()`. If ECH needs HTTPS RR data, the function delays TLS setup until that DNS information is available. On first entry, `cr_init_backend()` constructs a `rustls_client_config_builder`, applies requested TLS min/max versions, optional ECH-forced TLS 1.3, selected cipher suites, ALPN, verification policy, native or explicit CA trust, CRLs, client authentication, and key logging. It then builds the immutable rustls config and creates a hostname-bound `rustls_connection`.

Once the backend exists, `cr_connect()` repeatedly checks whether rustls still wants reads or writes. If rustls wants to write, `cr_send()` flushes pending TLS records through `cr_flush_out()` and the lower filter. If rustls wants to read, `tls_recv_more()` pulls encrypted bytes from the lower filter using `read_cb()`, feeds them into rustls, and processes newly received packets. When rustls reports the handshake finished, the code forces one more send because rustls may declare handshake completion before its final FINISHED bytes are written. After that it logs the negotiated protocol, ciphersuite, and key exchange group, optionally extracts every peer certificate into curl certinfo structures, marks `ssl_connection_complete`, and returns success.

After handshake completion, `cr_send()` accepts plaintext from curl, writes it into rustls with `rustls_connection_write()`, and flushes generated TLS records. If the flush blocks, it records `plain_out_buffered` so the already-buffered plaintext is not re-added on the next retry. `cr_recv()` does the inverse: it ensures rustls has encrypted input via `tls_recv_more()`, then drains plaintext with `rustls_connection_read()`. Shutdown sets `close_notify` once, flushes it, then repeatedly reads until the peer’s TLS close is observed or the operation would block.

## Dependencies
- External dependency: the file relies on the rustls FFI API from `<rustls.h>` for connection, config, verifier, root store, crypto-provider, ECH, key-log, random, and certificate APIs.
- Curl integration dependencies include `urldata.h`, `cf-dns.h`, `curl_trc.h`, `httpsrr.h`, `vtls/vtls.h`, `vtls/vtls_int.h`, `vtls/keylog.h`, `vtls/cipher_suite.h`, and `vtls/x509asn1.h`.
- File and utility helpers include `curlx/fopen.h`, `curlx/strerr.h`, and, under `USE_ECH`, `curlx/base64.h`.
- Major behavior is compile-time gated by `USE_RUSTLS` and `USE_ECH`.

## Integration points
- `Curl_ssl_rustls` is the main registration point into curl’s generic VTLS backend dispatch.
- The backend pulls peer trust inputs from curl SSL configuration (`CAfile`, `ca_info_blob`, `CRLfile`, `native_ca_store`, client cert/key fields) and peer metadata from `connssl->peer.hostname`.
- DNS HTTPS RR integration matters for ECH because `init_config_builder_ech()` and `cr_ech_need_httpsrr()` depend on `Curl_conn_dns_get_https()` and `Curl_conn_dns_resolved_https()`.
- Certinfo integration uses `Curl_ssl_init_certinfo()` and `Curl_extract_certinfo()` after handshake completion.
- Key logging integration is handled through `Curl_tls_keylog_open()`, `Curl_tls_keylog_enabled()`, and `Curl_tls_keylog_write_line()`.
- Lower-layer transport integration is purely through the connection filter chain, not direct sockets.

## Risks
- The send path is stateful: `plain_out_buffered` must exactly represent plaintext already accepted by rustls but not fully flushed to the socket, or retries can duplicate or drop application bytes.
- Verification policy branches are broad: no verification, platform verification, explicit root store verification, CRL augmentation, and ECH all change configuration materially. Untested combinations could fail late in handshake.
- rustls handshake completion has a known nuance documented in the file: rustls can stop reporting “handshaking” before the final FINISHED message is flushed. The extra send is required for correctness.
- Client authentication support is file-based and requires matching certificate/key inputs. Missing one side or malformed files fail hard during configuration.
- ECH is sensitive to build capabilities (`rustls_supported_hpke()`), DNS-delivered ECHConfig availability, and command-line base64 decoding. Hard-fail behavior depends on curl’s ECH mode bits.
- This backend does not expose some features the OpenSSL backend does, such as engine/provider hooks or channel binding retrieval, so generic code must respect the capability bitmask.

## Test/build signals
- Build signals include successful linkage against rustls-ffi APIs used for config builders, verifiers, ALPN, ECH, key logging, random generation, and certificate access.
- Runtime trace signals are dense: `CURL_TRC_CF`, `infof`, and `failf` report handshake progress, ALPN offers, blocked reads/writes, ciphersuite selection failures, certificate parsing failures, and shutdown progress.
- The `Curl_ssl_rustls.supports` bitmask is a concise integration signal for features expected to work in this backend.
- High-value tests suggested by this file are: handshake retries on nonblocking sockets, partial write recovery via `plain_out_buffered`, CA blob loading, platform verifier use, CRL parsing, client cert/key validation, ECH with HTTPS RR and explicit config, certinfo extraction, and shutdown on peers that do or do not send `close_notify`.
