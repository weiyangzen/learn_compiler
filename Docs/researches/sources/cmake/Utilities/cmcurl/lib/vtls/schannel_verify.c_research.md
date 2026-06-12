# Research: sources/cmake/Utilities/cmcurl/lib/vtls/schannel_verify.c

## Purpose
Implements Schannel-specific manual certificate and hostname verification. This file is used when the Schannel backend cannot delegate verification entirely to the OS default trust flow, especially for custom CA bundles and explicit hostname matching.

## Important APIs/data structures
- `add_certs_data_to_store()` and `add_certs_file_to_store()`: parse PEM CA certificates from memory or disk and load them into a Windows memory certificate store.
- `cert_get_name_string()`: extracts DNS names from the server certificate, using different strategies for Windows 8+ and older systems.
- `get_num_host_info()` and `struct num_ip_data`: encode numeric IPv4/IPv6 targets for direct comparison against SAN IP entries.
- `get_alt_name_info()`: decodes the `subjectAltName` extension with `CryptDecodeObjectEx`.
- `Curl_verify_host()`: validates the connected hostname/IP against SAN entries or certificate names.
- `Curl_verify_certificate()`: builds a certificate chain, optionally against a custom CA store, interprets trust errors, and optionally invokes `Curl_verify_host()`.
- Compatibility structs `cert_chain_engine_config_win8` and `cert_chain_engine_config_win7`: allow correct `CERT_CHAIN_ENGINE_CONFIG` sizing across Windows versions.

## Control flow
- If manual CA validation is required, `Curl_verify_certificate()` first fetches the remote certificate context from the Schannel security context.
- When a CA file or CA blob is configured and Schannel is in manual-validation mode, it tries to reuse a cached memory trust store from `schannel.c`; otherwise it creates a new in-memory certificate store and loads PEM certificates from the file/blob.
- It then configures a certificate chain engine, with partial-chain support enabled on Windows 8+ unless `no_partialchain` is set, and calls `CertGetCertificateChain`.
- The resulting trust status is reduced to a meaningful subset of errors; revocation-related flags can be relaxed in best-effort mode.
- If trust checks pass and `verifyhost` is enabled, `Curl_verify_certificate()` calls `Curl_verify_host()`.
- `Curl_verify_host()` fetches the remote certificate, detects whether the target is a numeric IP or DNS name, extracts alternate names, and either compares IP SAN blobs exactly or loops through DNS names using `Curl_cert_hostcheck()`.
- All Windows-allocated certificate/extension structures are explicitly released before returning.

## Dependencies
- Schannel backend state and cache helpers from `schannel.h` and `schannel_int.h`.
- Generic hostname matching from `vtls/hostcheck.h`.
- Generic vtls config accessors from `vtls/vtls.h` and `vtls/vtls_int.h`.
- Windows Crypto APIs including `CertOpenStore`, `CertAddCertificateContextToStore`, `CertCreateCertificateChainEngine`, `CertGetCertificateChain`, `CertGetNameString`, `CertFindExtension`, and `CryptDecodeObjectEx`.
- Curl helpers for file I/O, UTF-8/TCHAR conversion, inet parsing, version detection, and WinAPI error formatting.

## Integration points
- Invoked only from `schannel.c`, after or alongside the SSPI handshake.
- Consumes custom CA store cache entries produced by `Curl_schannel_get_cached_cert_store()` / `Curl_schannel_set_cached_cert_store()`.
- Uses `Curl_ssl_cf_get_primary_config()` and `Curl_ssl_cf_get_config()` to honor connection-level TLS settings such as `verifyhost`, `verifypeer`, `no_revoke`, `revoke_best_effort`, and `no_partialchain`.

## Risks
- CA bundle loading only understands PEM blocks matching the explicit `BEGIN/END CERTIFICATE` markers; malformed bundles fail fast.
- The manual trust path is Windows-version-sensitive, especially around chain-engine sizing and partial-chain behavior.
- Hostname verification has separate branches for Win8+ and older platforms; regressions can be OS-specific.
- The file intentionally hard-fails on various certificate parsing anomalies, which is safer but can reduce interoperability with unusual certificate encodings.
- Trust-store caching must stay aligned with the configured CA file/blob; digest/path mismatches are used to invalidate reuse.

## Test/build signals
- The file is compiled only for `USE_SCHANNEL` and `USE_WINDOWS_SSPI`, so Windows Schannel builds are the relevant coverage target.
- Runtime logging reports certificate import counts, CA parsing failures, chain-engine creation issues, trust-error categories, and hostname match results, providing strong integration-test observability.
- The hard 1 MiB CA file limit and explicit malformed-bundle messages are good signals for negative-path tests.
