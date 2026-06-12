# Research: sources/cmake/Source/cmCurl.h

## Purpose
Declares CMake's small libcurl utility surface. It exposes the compatibility wrappers that other network-facing code uses.

## Important APIs/Data Structures
The header declares TLS-version conversion helpers, `cmCurlSetCAInfo`, `cmCurlSetNETRCOption`, `cm_curl_global_init`, and `cm_curl_easy_init`. It also backfills `CURL_WRITEFUNC_ERROR` for older curl versions.

## Control Flow
Callers first initialize curl globally, then create easy handles and apply CA or `.netrc` options as needed. String-returning helpers report configuration failures without throwing.

## Dependencies
Includes libcurl headers plus `cm::optional` and `cm::string_view`. Most platform and version branching remains in the implementation.

## Integration Points
This header is intended for any CMake component that performs HTTP(S) transfers and wants centralized curl policy. It prevents repeated version-compatibility code throughout the source tree.

## Risks
The API exposes raw `CURL*` handles, so ownership and lifetime stay with callers. The semantic meaning of TLS constants and netrc options ultimately comes from libcurl, which can vary by version and backend.

## Test/Build Signals
Build-time compatibility is signaled by the header's version shims. Functional behavior is mostly validated through higher-level transfer tests rather than direct unit coverage of these declarations.
