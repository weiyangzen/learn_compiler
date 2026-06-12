# Research: sources/cmake/Utilities/cmcurl/lib/vtls/cipher_suite.h

## Purpose
This header publishes the cipher-suite translation interface used by TLS backends that need to convert between human-readable cipher names and IANA cipher suite IDs. It is the narrow public contract for the implementation in `cipher_suite.c`.

## Important APIs/Data Structures
- `uint16_t Curl_cipher_suite_lookup_id(const char *cs_str, size_t cs_len)`: resolves a single cipher suite name to its IANA ID, or returns `0` if unknown.
- `uint16_t Curl_cipher_suite_walk_str(const char **str, const char **end)`: iterates over a cipher-list string, updates caller-owned pointers, and returns the current suite ID if recognized.
- `int Curl_cipher_suite_get_str(uint16_t id, char *buf, size_t buf_size, bool prefer_rfc)`: converts an IANA ID back to a cipher suite string, with an RFC-name preference toggle.

## Control Flow
There is no executable logic in the header. Control flow is defined by how callers sequence the API:
1. Parse or isolate a cipher suite string.
2. Call `Curl_cipher_suite_lookup_id()` for direct conversion or `Curl_cipher_suite_walk_str()` for repeated list parsing.
3. Optionally call `Curl_cipher_suite_get_str()` when a backend or diagnostic path needs a printable suite name.

The pointer-updating signature of `Curl_cipher_suite_walk_str()` implies a stateful caller loop over a larger input string.

## Dependencies
- Includes `curl_setup.h` for common typedefs such as `size_t`, `uint16_t`, and `bool`.
- Exposed only when `USE_MBEDTLS` or `USE_RUSTLS` is defined, matching the implementation's compile guard.

## Integration Points
- `mbedtls.c` uses the interface to accept OpenSSL-style and RFC-style cipher names even though mbedTLS itself prefers numeric cipher suite identifiers.
- rustls support can use the same interface for similar translation needs.
- Because the header does not expose implementation data structures, callers are insulated from the compression-table internals in `cipher_suite.c`.

## Risks
- The API uses `0` as the "unknown cipher" sentinel, so callers must explicitly treat `0` as failure and not as a valid suite.
- `Curl_cipher_suite_walk_str()` mutates caller pointers; misuse can lead to skipped tokens or infinite loops.
- The reverse-formatting API intentionally permits truncation, so insufficient buffers can degrade diagnostics.
- The narrow compile guard means code that includes this header must already be backend-aware.

## Test/Build Signals
- Build visibility is conditioned on `USE_MBEDTLS || USE_RUSTLS`, so consumers must match those backend selections.
- The header comments describe intended buffer sizing and parsing behavior, which are useful clues for unit tests and misuse detection.
- No inline logic or macros are present, so behavioral tests live in the implementation and its backend call sites rather than in the header itself.
