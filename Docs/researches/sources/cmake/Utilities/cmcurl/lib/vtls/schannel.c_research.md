# Research: sources/cmake/Utilities/cmcurl/lib/vtls/schannel.c

## Purpose
Implements the Schannel TLS backend for cmcurl on Windows. This file owns the Schannel-specific handshake, credential acquisition, encrypted send/receive paths, shutdown, ALPN negotiation, certificate-info extraction, pinned-public-key checks, and the backend vtable registration exposed through `Curl_ssl_schannel`.

## Important APIs/data structures
- `struct schannel_ssl_backend_data`: per-connection backend state with encrypted/decrypted buffers, shared credential/context handles, stream sizes, ALPN/manual-validation flags, renegotiation state, and shutdown/close-notify tracking.
- `struct Curl_schannel_cred`: reusable Schannel credential handle plus SNI hostname and client certificate store lifetime management.
- `struct Curl_schannel_ctxt`: wrapper for Schannel `CtxtHandle`.
- `struct sbuffer`: generic growable buffer used for cached encrypted (`encdata`) and decrypted (`decdata`) data.
- `struct schannel_cert_share`: per-multi cached CA store keyed under `multi->proto_hash` for CA bundle reuse.
- `schannel_set_ssl_version_min_max()`: maps libcurl TLS version policy onto Schannel protocol flags, with Windows build gating for TLS 1.3.
- `acquire_sspi_handle()` / `schannel_acquire_credential_handle()`: build `SCH_CREDENTIALS` or legacy `SCHANNEL_CRED`, configure revocation/default-cred behavior, load client certificates, and call `AcquireCredentialsHandle`.
- `schannel_connect_step1()`, `schannel_connect_step2()`, `schannel_connect_step3()`: three-step nonblocking handshake state machine.
- `schannel_send()` / `schannel_recv()`: wrap `EncryptMessage` and `DecryptMessage` over the lower connection filter.
- `schannel_shutdown()` / `schannel_close()`: close-notify flow, context destruction, and cached credential refcount release.
- `Curl_schannel_get_cached_cert_store()` / `Curl_schannel_set_cached_cert_store()`: reuse CA stores for manual validation.

## Control flow
- Handshake entry is `schannel_connect()`, which advances `ssl_connect_1 -> ssl_connect_2 -> ssl_connect_3 -> ssl_connect_done`.
- Step 1 decides whether manual certificate validation is needed, optionally reuses a cached credential object from the TLS session cache, otherwise acquires fresh credentials, prepares optional ALPN input, allocates the security context, calls `InitializeSecurityContext`, and sends the first token.
- Step 2 drives the iterative handshake. It grows encrypted/decrypted buffers, reads encrypted records from the next filter, feeds them into `InitializeSecurityContext`, sends any reply tokens, handles `SEC_E_INCOMPLETE_MESSAGE`, preserves `SECBUFFER_EXTRA`, and transitions to step 3 on `SEC_E_OK`.
- After the handshake token exchange, step 2 also runs pinned-public-key verification and, when using manual validation, calls `Curl_verify_certificate()`. If peer verification is disabled but host verification is enabled, it falls back to `Curl_verify_host()`.
- Step 3 validates returned context capabilities, reads negotiated ALPN, stores the reusable credential handle in the shared SSL session cache, optionally exports certificate chain details into `CURLOPT_CERTINFO`, and marks the connection complete.
- `schannel_recv()` prefers returning already decrypted bytes, otherwise reads encrypted data, decrypts via `DecryptMessage`, preserves extra encrypted bytes, handles renegotiation via `SEC_I_RENEGOTIATE`, records close-notify via `SEC_I_CONTEXT_EXPIRED`, and converts abrupt EOF without close-notify into a receive error.
- `schannel_send()` queries stream sizes, encrypts plaintext into header/payload/trailer buffers, and loops until the whole TLS record is written because partial encrypted-record delivery is not supported.
- `schannel_recv_renegotiate()` temporarily re-enters the handshake state machine from the data path, partially blocking on socket readiness to avoid deadlock when callers are only polling one direction.
- Shutdown applies `SCHANNEL_SHUTDOWN`, emits a close-notify token, and then consumes peer close-notify if possible before `schannel_close()` frees the context, decrements credential refs, and releases buffers.

## Dependencies
- Internal vtls abstractions from `vtls/vtls.h`, `vtls/vtls_int.h`, and `vtls/vtls_scache.h`.
- Schannel verification helpers from `vtls/schannel.h` and `vtls/schannel_int.h`.
- Windows SSPI/Crypto APIs such as `AcquireCredentialsHandle`, `InitializeSecurityContext`, `EncryptMessage`, `DecryptMessage`, `ApplyControlToken`, `Cert*`, `Crypt*`, and `PFXImportCertStore`.
- Generic curl infrastructure: connection filters, progress timers, socket readiness helpers, SHA-256 helpers, ASN.1/X.509 parsing, Windows-version probing, UTF-8/TCHAR conversion, and diagnostics.

## Integration points
- Exported backend descriptor `Curl_ssl_schannel` plugs into the generic vtls dispatcher in `vtls.c`.
- Calls `Curl_verify_certificate()` and `Curl_verify_host()` from `schannel_verify.c` for manual validation and hostname checks.
- Uses the shared SSL session cache object APIs from `vtls_scache.c` to reuse Schannel credential handles and to coordinate cache locking.
- Stores CA-store cache entries in `data->multi->proto_hash`, so reuse depends on multi-handle lifetime rather than per-connection state.
- Returns the native `CtxtHandle` via `schannel_get_internals()` for `CURLINFO_TLS_SSL_PTR`/`CURLINFO_TLS_SESSION`.
- Populates `cf->conn->sslContext` on supported builds for IIS extended protection integration.

## Risks
- TLS 1.3 support is gated both by Windows build and by whether the caller configured a legacy cipher list; setting `CURLOPT_SSL_CIPHER_LIST` can silently downgrade effective protocol capability.
- Manual CA bundle validation is only available on Windows 7+ and only when custom CA data is configured, creating OS-version-dependent behavior.
- Renegotiation handling is complex and partially blocking; bugs here can cause stalls, timeout surprises, or state corruption across recv/send interleavings.
- `schannel_send()` insists on writing a full encrypted record before reporting success, so lower-layer backpressure can amplify latency.
- Close-notify enforcement treats abrupt peer close as an error, which is safer against truncation but may expose interoperability issues with peers that skip TLS shutdown.
- Credential objects are reference-counted across connections and the shared cache; leaks or double releases would be backend-wide resource hazards.

## Test/build signals
- Entire file is compiled only under `USE_SCHANNEL` and hard-errors if `USE_WINDOWS_SSPI` is absent.
- Numerous compatibility shims indicate this code is expected to build across varied Windows SDK and mingw versions, including optional ALPN/TLS 1.3 constants.
- Debug instrumentation is split between standard verbose logging and `CURL_SCHANNEL_DEV_DEBUG`, signaling that recv/renegotiation paths are expected trouble spots.
- Runtime behavior visibly reports ALPN offers/results, revocation policy, credential reuse, renegotiation, shutdown, and CA-store caching, which are useful signals for integration testing.
