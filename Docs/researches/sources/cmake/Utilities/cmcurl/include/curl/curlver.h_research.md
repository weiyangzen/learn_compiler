# Research: sources/cmake/Utilities/cmcurl/include/curl/curlver.h

## Purpose
`curlver.h` is the generated version-information header for libcurl. It isolates release identity, version comparison helpers, and package copyright metadata from the rest of the API.

## Important APIs/data structures
- Version strings and parts: `LIBCURL_VERSION`, `LIBCURL_VERSION_MAJOR`, `LIBCURL_VERSION_MINOR`, `LIBCURL_VERSION_PATCH`.
- Numeric version encoding: `LIBCURL_VERSION_NUM`.
- Build timestamp metadata: `LIBCURL_TIMESTAMP`.
- Comparison helpers: `CURL_VERSION_BITS(x, y, z)` and `CURL_AT_LEAST_VERSION(x, y, z)`.
- Legal/package marker: `LIBCURL_COPYRIGHT`.

## Control flow
There is no runtime control flow here. Consumers include this header to gate source-level compatibility decisions with preprocessor comparisons. The intended path is: inspect `LIBCURL_VERSION_NUM` directly or use `CURL_AT_LEAST_VERSION` to conditionally compile newer API usage.

## Dependencies
- Self-contained; it does not include other headers.
- It is consumed by `curl.h`, which exposes the values to downstream users.

## Integration points
- `curl.h` includes this header near the top, so version macros become available from the umbrella include.
- Build scripts and conditional compilation logic can use `LIBCURL_VERSION_NUM` and `CURL_AT_LEAST_VERSION` to fence code that depends on newer options or symbols.
- Comments note that curl’s own configure/release tooling expects the full literal numeric form of `LIBCURL_VERSION_NUM`.

## Risks
- `LIBCURL_TIMESTAMP` is marked `[unreleased]` in this snapshot, so any workflow expecting a finalized tarball timestamp would need to treat this tree as a non-release state.
- The numeric format is hex-encoded `0xXXYYZZ`; incorrect decimal assumptions would break version comparisons.
- Because this file is generated, hand edits would likely diverge from release tooling expectations.

## Test/build signals
- The file itself is a build signal: it declares `LIBCURL_VERSION "8.20.0"` and `LIBCURL_VERSION_NUM 0x081400`.
- `CURL_AT_LEAST_VERSION` is the intended compile-time compatibility test.
- The header comment explicitly says it is generated at release time, which is relevant when validating vendored source freshness.
