# Research: sources/cmake/Utilities/cmcurl/lib/vtls/cipher_suite.c

## Purpose
This file implements libcurl's backend-neutral cipher-suite name mapper for TLS backends that can accept IANA cipher IDs but do not natively understand OpenSSL-style cipher list strings. It exists specifically for `USE_MBEDTLS` and `USE_RUSTLS`, and bridges user-provided cipher names to numeric suite IDs and back.

## Important APIs/Data Structures
- `struct cs_entry`: compact table row containing a 16-bit IANA cipher ID plus a 6-byte compressed token encoding of the cipher name.
- `cs_txt`: shared token dictionary for cipher name fragments such as `TLS`, `ECDHE`, `AES128`, `SHA256`, `CHACHA20`, `CAMELLIA`, and `ARIA`.
- `cs_list[]`: static lookup table containing both RFC/IANA-style names (`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`) and OpenSSL-style aliases (`ECDHE-RSA-AES128-GCM-SHA256`) for the same numeric ID.
- `Curl_cipher_suite_lookup_id(const char *cs_str, size_t cs_len)`: maps a cipher suite string to its IANA ID.
- `Curl_cipher_suite_walk_str(const char **str, const char **end)`: tokenizes a cipher list string separated by whitespace, colon, comma, or semicolon and returns the next recognized ID.
- `Curl_cipher_suite_get_str(uint16_t id, char *buf, size_t buf_size, bool prefer_rfc)`: reconstructs a printable cipher string from an ID.
- Internal helpers:
  - `cs_str_to_zip()`: tokenizes and compresses a name into six packed bytes.
  - `cs_zip_to_str()`: expands the packed encoding back into a printable name.
  - `cs_is_separator()`: list parser separator test.

## Control Flow
Incoming lookup starts in `Curl_cipher_suite_lookup_id()`, which first compresses the candidate string with `cs_str_to_zip()`. The helper chooses `_` separators for RFC names beginning with `TLS` and `-` separators otherwise, validates that each token exists in `cs_txt`, and packs up to eight token indices into 48 bits. The public lookup function then performs a linear scan over `cs_list[]` for a matching compressed payload and returns the corresponding IANA ID or `0` when no entry matches.

String-walking for cipher lists starts in `Curl_cipher_suite_walk_str()`. It skips separators, finds the next token boundary, and delegates the substring to `Curl_cipher_suite_lookup_id()`. That makes the function suitable for backends that need to parse user-supplied cipher lists one suite at a time.

Reverse lookup starts in `Curl_cipher_suite_get_str()`. It scans `cs_list[]` for the requested ID, prefers RFC names when `prefer_rfc` is true and OpenSSL aliases otherwise, and falls back to the first matching representation if the preferred form is absent. It then expands the stored 6-byte encoding with `cs_zip_to_str()`. On expansion failure it emits `TLS_UNKNOWN_0x%04x`.

## Dependencies
- Compile-time gated by `USE_MBEDTLS` or `USE_RUSTLS`.
- Includes `curl_setup.h` and its own header `vtls/cipher_suite.h`.
- Uses core curl helpers and macros indirectly through `curl_setup.h`, including `curl_strnequal`, `curl_msnprintf`, `memcmp`, and `CURL_ARRAYSIZE`.

## Integration Points
- mbedTLS uses these routines to support `CURLOPT_SSL_CIPHER_LIST` in `mbedtls.c`, including mixed RFC/OpenSSL naming.
- rustls can reuse the same mapper when it accepts numeric IANA suite lists rather than OpenSSL-native strings.
- The public header exports all three entry points, so the file acts as a small translation service within the `vtls` layer.

## Risks
- The lookup table is manually curated. Missing aliases or incorrect IDs directly surface as "unknown cipher" behavior in dependent backends.
- Compression depends on the token dictionary and the enum staying perfectly synchronized. Any mismatch corrupts both forward and reverse lookup.
- Lookup is linear over `cs_list[]`. That is acceptable for configuration-time parsing, but it is not optimized for high-frequency use.
- `Curl_cipher_suite_walk_str()` treats unrecognized tokens as ID `0` and relies on callers to decide whether to warn, skip, or fail.
- Buffer truncation in reverse formatting is silent by design; callers must provide sufficient space.

## Test/Build Signals
- The file is excluded entirely unless `USE_MBEDTLS` or `USE_RUSTLS` is enabled.
- A source comment explicitly points at `tests/unit/unit3205.c`, indicating unit coverage for the lookup table and conversion logic.
- The parser comments and separator handling show that it is intended for user-facing cipher list inputs, not just internal IDs.
- The table includes many mbedTLS-only entries under `#ifdef USE_MBEDTLS`, so build outputs differ by backend configuration.
