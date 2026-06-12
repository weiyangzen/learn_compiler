# Research: sources/cmake/Utilities/cmcurl/lib/idn.c

## Purpose
`idn.c` provides internationalized domain name conversion helpers. It detects non-ASCII hostnames and converts them to an ASCII-compatible form for network use, and it also exposes reverse decode helpers for user-facing IDN handling when the chosen platform backend supports it.

## Important APIs/Data Structures
- `Curl_is_ASCII_name()`: cheap ASCII-only hostname test.
- `Curl_idn_decode()` and `Curl_idn_encode()`: public wrappers around backend-specific decode/encode helpers.
- `Curl_idnconvert_hostname()`: the main integration function that mutates a `struct hostname` so `host->name` points at an ASCII-safe converted allocation when needed.
- `Curl_free_idnconverted_hostname()`: frees the `encalloc` allocation stored on `struct hostname`.
- Backend-specific helpers:
  - libidn2 path: `idn_decode()` and `idn_encode()` use `idn2_lookup_*` and `idn2_to_unicode_8z8z()`
  - Apple path: `mac_idn_to_ascii()` and `mac_ascii_to_idn()` use ICU `uidna` plus `iconv`
  - Win32 path: `win32_idn_to_ascii()` and `win32_ascii_to_idn()` use `IdnToAscii` and `IdnToUnicode`

## Control Flow
- `Curl_is_ASCII_name()` returns early for `NULL` and otherwise scans for any byte with the high bit set.
- `Curl_idnconvert_hostname()` always sets `host->dispname = host->name` first, then only performs conversion when `USE_IDN` is enabled and the name is non-ASCII.
- The decode path is backend-selected at compile time:
  - libidn2 tries NFC/nontransitional processing first and falls back to transitional mode for compatibility,
  - Windows and Apple use native conversion APIs.
- Public `Curl_idn_decode()` and `Curl_idn_encode()` wrap backend results and normalize ownership by duplicating libidn2-returned strings into curl-owned allocations.
- `Curl_idn_decode()` rejects zero-length converted names as malformed.
- When conversion succeeds in `Curl_idnconvert_hostname()`, the decoded ASCII form becomes both `host->name` and `host->encalloc`, preserving ownership for later cleanup.

## Dependencies
- Always depends on `urldata.h` and `idn.h`.
- Backend-specific dependencies are compile-time selected: libidn2, Apple ICU/iconv/langinfo, or Windows IDN APIs.

## Integration Points
- Called from hostname/URL processing before connection setup so network-facing code can operate on ASCII-safe hostnames.
- `struct hostname` carries both the display name and the allocated encoded form, letting higher layers present the original name while using the converted one for sockets/TLS/DNS.

## Risks
- Backend behavior differs across platforms; normalization, error handling, and maximum accepted hostname length are not identical.
- The Apple path uses fixed-size buffers (`MAX_HOST_LENGTH`), so long hostnames fail with `CURLE_URL_MALFORMAT`.
- Conversion semantics are subtle: the function named `Curl_idn_decode()` is used by `Curl_idnconvert_hostname()` to transform non-ASCII hostnames into the stored network form, so callers must trust the file's naming conventions rather than assume human-readable decode semantics.

## Test/Build Signals
- `USE_IDN` is enabled only when one of `USE_LIBIDN2`, `USE_WIN32_IDN`, or `USE_APPLE_IDN` is set.
- Non-IDN builds keep `Curl_idnconvert_hostname()` as a no-op beyond setting `dispname`.
- Good validation signals include ASCII fast-path behavior, libidn2 fallback to transitional mode, rejection of malformed names, and correct cleanup via `Curl_free_idnconverted_hostname()`.
