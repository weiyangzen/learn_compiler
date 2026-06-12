# Research: sources/cmake/Utilities/cmcurl/lib/md5.c

## Purpose
`md5.c` provides MD5 and HMAC-MD5 support for curl features that still require it, notably NTLM without SSPI and HTTP Digest authentication. Like `md4.c`, it selects a platform crypto backend first and falls back to a bundled implementation otherwise.

## Important APIs and Data Structures
- `Curl_md5it()` is the one-shot MD5 helper.
- `Curl_MD5_init()`, `Curl_MD5_update()`, and `Curl_MD5_final()` expose an incremental digest interface through `struct MD5_context`.
- `const struct HMAC_params Curl_HMAC_MD5` and `const struct MD5_params Curl_DIGEST_MD5` publish MD5 function tables for other auth code.
- Backend-local `my_md5_ctx`, `my_md5_init()`, `my_md5_update()`, and `my_md5_final()` abstract the chosen crypto provider.
- The bundled implementation uses `struct md5_ctx`, `my_md5_body()`, and the standard MD5 round macros `MD5_F/G/H/H2/I`, `MD5_STEP`, `MD5_SET`, and `MD5_GET`.

## Control Flow
- The file is compiled when curl needs NTLM core MD5 or Digest auth MD5.
- Preprocessor logic chooses GnuTLS/nettle, OpenSSL, wolfSSL, mbedTLS PSA, CommonCrypto, Win32 Crypto, or the bundled implementation.
- `Curl_md5it()` initializes a local context, updates it in `UINT_MAX`-bounded chunks, and finalizes a 16-byte digest.
- `Curl_MD5_init()` allocates a generic `MD5_context`, allocates the backend hash context buffer of the advertised size, and runs the backend init hook.
- `Curl_MD5_update()` and `Curl_MD5_final()` dispatch through the selected function table, with `Curl_MD5_final()` also freeing the allocated context objects.

## Dependencies
- The file includes `curl_md5.h` and `curl_hmac.h` for exported types and function-table definitions.
- Backend branches depend on the corresponding crypto library headers.
- The bundled implementation uses curl allocation helpers and basic portability macros.

## Integration Points
- `Curl_HMAC_MD5` is designed to plug directly into curl's generic HMAC framework.
- `Curl_DIGEST_MD5` and the incremental `Curl_MD5_*` API support auth code that wants reusable digest contexts instead of a one-shot hash.
- `Curl_md5it()` gives internal callers a simple buffer-in/buffer-out helper when streaming state is unnecessary.

## Risks
- MD5 is also obsolete cryptographically; the file is compatibility infrastructure for legacy auth schemes.
- Backend variability is broader than in `md4.c`, especially with the PSA/mbedTLS branch and OpenSSL deprecation guards.
- `Curl_MD5_init()` owns two heap allocations and requires callers to pair successful initialization with `Curl_MD5_final()` to avoid leaks.
- The bundled implementation is security-sensitive byte-manipulation code and must remain bit-exact across architectures.

## Test/Build Signals
- The file is compiled only when either `(USE_CURL_NTLM_CORE && !USE_WINDOWS_SSPI)` or Digest auth support is enabled.
- `@unittest: 1601` is attached to `Curl_md5it()`, giving a direct unit-test signal.
- Exported tables `Curl_HMAC_MD5` and `Curl_DIGEST_MD5` are additional link-time/build-time signals that the MD5 services are present.
