# Research: sources/cmake/Utilities/cmcurl/include/curl/header.h

## Purpose
`header.h` exposes libcurl’s structured response-header inspection API. It lets callers query individual headers or iterate headers after a request without parsing raw callback streams themselves.

## Important APIs/data structures
- `struct curl_header` with `name`, `value`, `amount`, `index`, `origin`, and private `anchor`.
- Origin flags: `CURLH_HEADER`, `CURLH_TRAILER`, `CURLH_CONNECT`, `CURLH_1XX`, `CURLH_PSEUDO`.
- Result enum: `CURLHcode` with states such as `CURLHE_OK`, `CURLHE_BADINDEX`, `CURLHE_MISSING`, `CURLHE_NOHEADERS`, `CURLHE_NOREQUEST`, and `CURLHE_NOT_BUILT_IN`.
- Query functions: `curl_easy_header` and `curl_easy_nextheader`.

## Control flow
The caller performs a transfer on an easy handle, then either requests a specific header by name/index/origin via `curl_easy_header` or walks the stored header set with `curl_easy_nextheader`. The `request` parameter allows selection across request attempts or redirects, while `origin` filters which header classes are visible.

## Dependencies
- Depends on `CURL`, `size_t`, and `CURL_EXTERN` provided through the main curl headers.
- Does not include dependencies itself.

## Integration points
- Intended for post-transfer or in-progress header inspection tied to an easy handle.
- Complements, but does not replace, the raw `CURLOPT_HEADERFUNCTION` callback path defined in `curl.h`.
- Uses origin flags to differentiate normal response headers, trailers, CONNECT metadata, interim `1xx` headers, and pseudo-headers from protocols like HTTP/2 or HTTP/3.

## Risks
- `anchor` is explicitly private to libcurl and must not be interpreted or persisted by callers.
- `name` casing is not preserved canonically; the comment says it “might not use the same case,” so case-sensitive comparisons are risky.
- `CURLHE_NOT_BUILT_IN` means this API can be compiled out, so consumers should not assume universal availability.
- The `request` index and `amount/index` fields imply multiple instances and multiple request phases; code that assumes a single header occurrence will be fragile.

## Test/build signals
- Successful compilation against this header signals the build enabled the structured header API, though runtime `CURLHE_NOT_BUILT_IN` must still be handled.
- Error codes provide direct behavioral test cases for missing headers, bad indices, and no-header-yet states.
- The origin bitmask is a good target for tests that distinguish primary headers from trailers and interim responses.
