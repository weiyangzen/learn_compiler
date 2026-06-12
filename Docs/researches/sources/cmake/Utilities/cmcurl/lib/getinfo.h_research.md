# Research: sources/cmake/Utilities/cmcurl/lib/getinfo.h

## Purpose
Declares the internal information-query and info-reset functions used by curl’s easy-handle machinery.

## Important APIs/Data Structures
- `CURLcode Curl_getinfo(struct Curl_easy *data, CURLINFO info, ...)`
- `void Curl_initinfo(struct Curl_easy *data)`

## Control Flow
- The header itself has no runtime logic.
- Semantically, `Curl_initinfo()` is the reset step run before a transfer or after handle reset/duplication, while `Curl_getinfo()` is the typed query entry point serving user-facing getinfo requests.

## Dependencies
- Relies on `struct Curl_easy`, `CURLcode`, and `CURLINFO` being available from surrounding curl headers.
- No compile guard in this header; the declarations are broadly available because they are core easy-handle services.

## Integration Points
- `urldata` / easy-handle lifecycle code calls `Curl_initinfo()`.
- Public `curl_easy_getinfo` plumbing eventually reaches `Curl_getinfo()`.
- Protocol modules populate fields later read through these APIs.

## Risks
- Minimal header surface, but declaration drift from `getinfo.c` would affect a central public API path quickly.

## Test/Build Signals
- Build signal is linkage correctness across all curl builds.
- Runtime validation comes from broad `getinfo` API coverage rather than anything header-specific.
