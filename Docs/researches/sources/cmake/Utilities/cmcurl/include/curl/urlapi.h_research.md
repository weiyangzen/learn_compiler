# Research: sources/cmake/Utilities/cmcurl/include/curl/urlapi.h

## Purpose
`urlapi.h` declares libcurl’s structured URL handle API. It offers a parsed, mutable URL object model that avoids string-splicing logic in callers.

## Important APIs/data structures
- Opaque URL handle: `typedef struct Curl_URL CURLU`.
- Error enum: `CURLUcode` with parse, validation, absence, and capability failures such as `CURLUE_MALFORMED_INPUT`, `CURLUE_BAD_PORT_NUMBER`, `CURLUE_NO_HOST`, `CURLUE_BAD_QUERY`, `CURLUE_LACKS_IDN`, and `CURLUE_TOO_LARGE`.
- URL part enum: `CURLUPart` with `CURLUPART_URL`, `SCHEME`, `USER`, `PASSWORD`, `OPTIONS`, `HOST`, `PORT`, `PATH`, `QUERY`, `FRAGMENT`, `ZONEID`.
- Behavior flags: `CURLU_DEFAULT_PORT`, `CURLU_NO_DEFAULT_PORT`, `CURLU_DEFAULT_SCHEME`, `CURLU_NON_SUPPORT_SCHEME`, `CURLU_PATH_AS_IS`, `CURLU_DISALLOW_USER`, `CURLU_URLDECODE`, `CURLU_URLENCODE`, `CURLU_APPENDQUERY`, `CURLU_GUESS_SCHEME`, `CURLU_NO_AUTHORITY`, `CURLU_ALLOW_SPACE`, `CURLU_PUNYCODE`, `CURLU_PUNY2IDN`, `CURLU_GET_EMPTY`, `CURLU_NO_GUESS_SCHEME`.
- Lifecycle and accessors: `curl_url`, `curl_url_cleanup`, `curl_url_dup`, `curl_url_get`, `curl_url_set`, `curl_url_strerror`.

## Control flow
The handle lifecycle is explicit. Callers create a `CURLU` object with `curl_url`, populate it wholesale or part-by-part using `curl_url_set`, extract normalized components using `curl_url_get`, duplicate with `curl_url_dup` if needed, and finally free the handle with `curl_url_cleanup`. Strings returned by `curl_url_get` are separately allocated and must be released with `curl_free`, so data ownership extends beyond the handle’s lifetime.

## Dependencies
- Includes local `curl.h`.
- Reuses `CURL_EXTERN` and `curl_free` conventions from the core API.

## Integration points
- `CURLOPT_CURLU` in `curl.h` accepts structured URLs from this API instead of raw URL strings.
- String extraction with flags such as punycode/IDN conversion, empty-query retention, or URL-decoding makes this API a normalization layer before transport configuration.
- `curl_url_strerror` matches the broader libcurl pattern of stringifying enum error codes for logging.

## Risks
- The large flag space means caller intent matters: mutually influential choices like guessing schemes, allowing spaces, or forbidding userinfo materially change parsing behavior.
- `curl_url_cleanup` does not free strings returned earlier by `curl_url_get`; ownership is intentionally split.
- Error codes distinguish “missing part” from “malformed input”, so collapsing them in wrappers would lose semantics.
- IDN-related flags expose build capability boundaries (`CURLUE_LACKS_IDN`), so behavior can differ across builds.

## Test/build signals
- This header provides clear parser-behavior test surfaces through its granular error codes and flags.
- Presence of `CURLUPART_ZONEID` and punycode/IDN flags signals a modern URL API rather than a minimal URL splitter.
- Integration with `CURLOPT_CURLU` is a strong build signal that easy-handle consumers can bypass raw URL strings.
