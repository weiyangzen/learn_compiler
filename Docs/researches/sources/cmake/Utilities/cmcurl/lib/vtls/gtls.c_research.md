# Research: sources/cmake/Utilities/cmcurl/lib/vtls/gtls.c

## Purpose
This file is libcurl's full GnuTLS backend implementation for the `vtls` layer. It owns GnuTLS global initialization, transport adapters, TLS session setup, certificate/trust configuration, handshake progression, session caching, optional early data, verification, encrypted I/O, shutdown, and backend registration through `Curl_ssl_gnutls`.

## Important APIs/Data Structures
- `struct gtls_ssl_backend_data`: per-connection backend payload containing `struct gtls_ctx`.
- `struct gtls_ctx` and `struct gtls_shared_creds` are declared in `gtls.h` and heavily used here.
- Transport shims:
  - `gtls_push()` maps GnuTLS writes to `Curl_conn_cf_send()`.
  - `gtls_pull()` maps GnuTLS reads to `Curl_conn_cf_recv()` and lazily triggers trust setup before certificate reception.
- Lifecycle:
  - `gtls_init()` / `gtls_cleanup()`
  - `gtls_connect()` and `gtls_connect_common()`
  - `gtls_close()` / `gtls_shutdown()`
- Session/trust setup:
  - `Curl_gtls_shared_creds_create()`, `Curl_gtls_shared_creds_up_ref()`, `Curl_gtls_shared_creds_free()`
  - `Curl_gtls_client_trust_setup()`
  - `Curl_gtls_ctx_init()`
  - `gtls_client_init()`
- Verification and reporting:
  - `Curl_gtls_verifyserver()`
  - `gtls_verify_ocsp_status()`
  - `pkp_pin_peer_pubkey()`
  - `Curl_gtls_report_handshake()`
- Session cache and early data:
  - `Curl_gtls_cache_session()`
  - `cf_gtls_update_session_id()`
  - `gtls_on_session_reuse()`
  - `gtls_send_earlydata()`
- Backend vtable: `const struct Curl_ssl Curl_ssl_gnutls`.

## Control Flow
Global startup begins in `gtls_init()`, which calls `gnutls_global_init()`. Global shutdown runs `gnutls_global_deinit()` and also closes the shared TLS key log file.

Per-connection setup starts in `gtls_connect_common()`. On `ssl_connect_1`, `gtls_connect_step1()` calls `Curl_gtls_ctx_init()`. That routine optionally pulls a serialized TLS session from libcurl's SSL session cache, chooses whether early data is possible, calls `gtls_client_init()` to allocate credentials and initialize `gnutls_session_t`, applies session reuse data, configures ALPN, runs any setup callback, and enables TLS key logging when supported.

`gtls_client_init()` is the main constructor for a client session. It rejects unsupported SSL versions, allocates shared certificate credentials, optionally configures TLS-SRP, computes the right GnuTLS priority string via `gnutls_set_ssl_version_min_max()` and `gtls_set_priority()`, loads client certificates when configured, binds credentials to the session, and enables OCSP stapling requests when `verifystatus` is on.

Handshake execution happens in `cf_gtls_handshake()`, called from `gtls_connect_common()` during `ssl_connect_2`. It runs `gnutls_handshake()`, maps nonblocking retry conditions to `CURLE_AGAIN`, lazily initializes trust anchors after `ClientHello` when needed, and converts GnuTLS errors into libcurl result codes.

Once the handshake succeeds, `gtls_connect_common()` advances to `ssl_connect_3`, reports the negotiated protocol/cipher, runs `gtls_verifyserver()`, marks the TLS connection complete, extracts negotiated ALPN, and finalizes early-data acceptance state. Verification itself is extensive: `Curl_gtls_verifyserver()` fetches the peer chain, optionally fills curl's certinfo store, validates trust status, supports Apple SecTrust fallback, checks time validity, verifies stapled OCSP status, validates an explicit issuer certificate if configured, checks hostname matching, optionally pins the server public key, and logs certificate details in verbose mode.

Encrypted application writes use `gtls_send()`, which loops on `gnutls_record_send()` until all bytes are written or a retry/error occurs. Reads use `gtls_recv()`, which handles ordinary record reads, retry conditions, and `GNUTLS_E_REHANDSHAKE` by invoking `cf_gtls_handshake()` again. Shutdown uses `gtls_shutdown()`, which optionally sends `close_notify` through `gnutls_bye()`, then drains inbound alerts/data until peer closure or retry/error.

Session persistence has two paths. For TLS 1.2 and lower, `gtls_verifyserver()` updates the session cache immediately after verification. For TLS 1.3, a handshake hook installed in `gtls_connect_step1()` captures later `NEW_SESSION_TICKET` messages and updates the cache via `cf_gtls_update_session_id()`. When early data is enabled, `gtls_send_earlydata()` flushes buffered application data before the normal handshake completes.

## Dependencies
- Build-time guard: `USE_GNUTLS`.
- External libraries:
  - GnuTLS core (`gnutls/gnutls.h`, `gnutls/x509.h`, `gnutls/abstract.h`, `gnutls/crypto.h`, `gnutls/ocsp.h`)
  - Nettle SHA-256 (`nettle/sha2.h`)
- Internal curl modules:
  - `vtls/keylog.h`, `vtls/vtls.h`, `vtls/vtls_int.h`, `vtls/vtls_scache.h`
  - `vtls/apple.h` for Apple trust fallback
  - `vtls/x509asn1.h` for certificate info extraction
  - `vauth/vauth.h`, `connect.h`, `progress.h`, `parsedate.h`
  - `curlx/strdup.h`, `curlx/fopen.h`

## Integration Points
- Exposes helper APIs declared in `gtls.h` and registers them into the shared backend descriptor `Curl_ssl_gnutls`.
- Integrates with libcurl's connection filter chain using `Curl_conn_cf_send()` and `Curl_conn_cf_recv()`.
- Uses libcurl's SSL session cache for session reuse and early data decisions.
- Connects to libcurl's ALPN negotiation layer through `Curl_alpn_copy()`, `Curl_alpn_set_negotiated()`, and `Curl_on_session_reuse()`.
- Emits verbose logging and certinfo via curl's diagnostics pipeline.
- Uses `Curl_tls_keylog_*()` to interoperate with `SSLKEYLOGFILE`.
- Can delegate trust validation to Apple SecTrust on supported builds.

## Risks
- This backend is heavily macro-gated. Behavior changes materially with `USE_GNUTLS_SRP`, `CURL_GNUTLS_EARLY_DATA`, `USE_APPLE_SECTRUST`, QUIC transport, and GnuTLS version level.
- Trust setup is intentionally lazy in `gtls_pull()`/`cf_gtls_handshake()`. That reduces upfront work but makes read-path behavior depend on prior handshake state and cached credentials.
- Shared credential caching only keys on a narrow set of trust inputs. The cache logic deliberately excludes some configurations, but any overlooked mutable input would risk stale trust anchors.
- Session reuse and early data have protocol-version-specific branches. Incorrect ALPN restriction or misread early-data limits would risk replaying data for the wrong application protocol.
- Verification mixes GnuTLS status bits, manual validity checks, optional Apple fallback, optional OCSP, explicit issuer checks, and pinning. That breadth is correct but increases regression surface.
- The shutdown/read paths depend on backend-specific retry semantics and may be sensitive to GnuTLS edge cases such as `GNUTLS_E_REHANDSHAKE` or partially delivered alerts.

## Test/Build Signals
- Hard build floor: `#error "too old GnuTLS version"` when `GNUTLS_VERSION_NUMBER < 0x030605`.
- TLS 1.3 early data support is explicitly gated to `GNUTLS_VERSION_NUMBER >= 0x03060d`.
- QUIC-specific priority handling requires TLS 1.3 and fails fast if the configured max version is too low.
- Feature flags advertised by `Curl_ssl_gnutls` include CA path, certinfo, pinned public key, CA blob, cipher list, CA cache, issuer certificate, CRL, and HTTPS proxy support.
- The source contains verbose trace hooks (`CURL_TRC_CF`, `infof`, `failf`) throughout handshake, session cache, and shutdown paths, which are useful runtime verification signals.
- The `gtls_cert_status_request()` vtable hook returns `TRUE`, signaling that this backend advertises OCSP status request capability.
