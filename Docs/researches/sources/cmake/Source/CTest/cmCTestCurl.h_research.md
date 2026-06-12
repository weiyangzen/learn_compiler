# Research: sources/cmake/Source/CTest/cmCTestCurl.h

## Purpose
Declares the reusable CTest curl wrapper and its option-parsing helper.

## Important APIs/Data Structures
`cmCTestCurlOpts` stores optional TLS version and peer verification decisions plus the special-case `VerifyHostOff` flag. `cmCTestCurl` exposes `UploadFile()`, `HttpRequest()`, `Escape()`, header/timeout/quiet setters, and private initialization helpers around a retained `CURL*`.

## Control Flow
The interface suggests a two-phase lifecycle: construct once with a `cmCTest*`, configure optional headers/timeouts/HTTP version, then perform one or more requests that reuse a prepared curl handle. Request methods are expected to call the private `InitCurl()` path before each transfer.

## Dependencies
The header requires `cm::optional`, raw curl declarations, STL strings/vectors, and a forward declaration of `cmCTest`. It intentionally keeps all libcurl interaction details behind the class boundary.

## Integration Points
Any submit or dashboard transport code can depend on this wrapper instead of manipulating libcurl directly. The setters indicate likely integration with submit handlers that need custom headers, proxy support, or HTTP/1.0 fallback behavior.

## Risks
The API is thin and stateful; callers must understand that configuration is object-level rather than per-call unless they create fresh instances. Because copy is deleted and the raw `CURL*` is owned internally, misuse is prevented at the type level but lifetime remains important.

## Test/Build Signals
This header’s main build signal is ABI consistency with libcurl types and the implementation’s state fields. Runtime tests need actual HTTP endpoints or mocks to cover the two request methods and option interactions.
