# Research: sources/cmake/Utilities/cmcurl/lib/escape.c

## Purpose
Implements URL percent-encoding and decoding helpers, compatibility wrappers for legacy API names, and small hex-formatting primitives used elsewhere in the library.

## Important APIs/data structures
- Public compatibility wrappers: `curl_escape`, `curl_unescape`, `curl_easy_escape`, `curl_easy_unescape`, `curl_free`.
- Internal decoder: `Curl_urldecode(const char *string, size_t length, char **ostring, size_t *olen, enum urlreject ctrl)`.
- Hex helpers: `Curl_hexencode`, `Curl_hexbyte`.

## Control flow
- `curl_easy_escape()` validates input, computes the effective length, allocates a `dynbuf` sized for worst-case `%XX` expansion, copies unreserved characters verbatim, and percent-encodes everything else in uppercase hex.
- `Curl_urldecode()` allocates an output buffer, scans the input, decodes valid `%hh` sequences, and optionally rejects control or zero bytes depending on `enum urlreject`.
- `curl_easy_unescape()` delegates to `Curl_urldecode(REJECT_NADA)`, then only stores `outlength` if the decoded size fits into `int`; otherwise it frees the decoded string and returns `NULL`.
- `Curl_hexencode()` writes lowercase hexadecimal into a caller buffer and always NUL-terminates when possible.
- `Curl_hexbyte()` emits a single uppercase hex byte.

## Dependencies
- `urldata.h`, `curlx/strparse.h`, `curl_printf.h`.
- Conversion helper `curlx_uztosi()` from the warnless layer.
- Declarations in [`escape.h`](sources/cmake/Utilities/cmcurl/lib/escape.h).

## Integration points
- Used by protocol modules in this subset, including [`dict.c`](sources/cmake/Utilities/cmcurl/lib/dict.c), [`file.c`](sources/cmake/Utilities/cmcurl/lib/file.c), and [`doh.c`](sources/cmake/Utilities/cmcurl/lib/doh.c).
- `curl_free()` provides ABI-safe deallocation for callers using libcurl-allocated strings.

## Risks
- `curl_easy_unescape()` uses `0` to mean “strlen input”, matching older libcurl conventions but easy to misuse.
- Rejection behavior depends on `enum urlreject`, so callers must choose correctly for security-sensitive paths.
- `curl_easy_escape()` returns `NULL` on several failure conditions without detailed diagnostics.

## Test/build signals
- Straightforward unit-test targets include percent-decoding edge cases, rejected control/zero bytes, size overflow handling, and output-length overflow for `curl_easy_unescape()`.
