# Research: sources/cmake/Source/cmCurl.cxx

## Purpose
Wraps libcurl setup and compatibility quirks that CMake needs for network operations. The file centralizes TLS-version parsing, CA bundle discovery, `.netrc` handling, and selected version-specific workarounds.

## Important APIs/Data Structures
Primary APIs are `cm_curl_global_init`, `cm_curl_easy_init`, `cmCurlParseTLSVersion`, `cmCurlPrintTLSVersion`, `cmCurlSetCAInfo`, and `cmCurlSetNETRCOption`. The `check_curl_result` macro accumulates libcurl configuration errors into user-facing strings.

## Control Flow
Global initialization optionally selects a safer SSL backend on affected macOS system-curl versions before calling `curl_global_init`. Per-handle setup functions parse user options, probe environment variables and common CA locations, set `CURLOPT_*` values with compatibility guards, and force HTTP/1.1 for curl 8.7.x because of known HTTP/2 regressions.

## Dependencies
Depends on libcurl, `cmSystemTools`, string helpers, and Windows-specific encoding/system headers for platform builds. The file is full of compile-time feature gates keyed off `LIBCURL_VERSION_NUM`, platform macros, and whether CMake uses a bundled curl.

## Integration Points
Higher-level download, upload, and package-fetching code can call these helpers to get consistent TLS and credential behavior without duplicating platform heuristics. It also mediates between user environment variables and libcurl option state.

## Risks
Most logic is compatibility glue for unstable external behavior, so upstream curl changes can invalidate assumptions. The CA discovery cascade is platform-sensitive and silent success depends on the presence of environment variables or conventional trust-store paths.

## Test/Build Signals
Compile-time `static_assert` and version shims catch some curl API drift. Runtime confidence comes from integration tests that exercise TLS, `.netrc`, and network transfers on different platforms rather than from isolated unit tests in this file.
