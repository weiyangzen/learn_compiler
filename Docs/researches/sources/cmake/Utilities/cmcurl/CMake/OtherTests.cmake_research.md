# Research: sources/cmake/Utilities/cmcurl/CMake/OtherTests.cmake

## Purpose
This script performs additional configure-time feature checks that do not fit the generic `CurlTests.c` model. It probes structure availability, header-driven thread-safety heuristics, and monotonic clock support.

## Important APIs/Data Structures
Key helpers and variables include `curl_add_header_include`, `HAVE_STRUCT_SOCKADDR_STORAGE`, `SIZEOF_STRUCT_SOCKADDR_STORAGE`, `HAVE_STRUCT_TIMEVAL`, `HAVE_GETADDRINFO_THREADSAFE`, `HAVE_H_ERRNO`, `HAVE_H_ERRNO_ASSIGNABLE`, `HAVE_H_ERRNO_SBS_ISSUE_7`, and `HAVE_CLOCK_GETTIME_MONOTONIC_RAW`.

## Control Flow
The script temporarily forces `CMAKE_TRY_COMPILE_TARGET_TYPE` to `STATIC_LIBRARY`, checks for `sockaddr_storage`, then compiles an inline program for `struct timeval`. For `getaddrinfo` thread-safety it first uses platform heuristics, then falls back to a sequence of compile checks involving `h_errno` availability and standards-mode assumptions. It also conditionally probes `CLOCK_MONOTONIC_RAW` on non-Windows systems.

## Dependencies
It depends on `CheckCSourceCompiles`, `CheckCSourceRuns`, `CheckTypeSize`, host socket/time headers, and platform variables such as `WIN32`, `APPLE`, and `BSD`. It also interacts with CMake’s check-state push/pop machinery.

## Integration Points
The resulting cache variables inform later cmcurl compilation paths and portability definitions. This file complements `Macros.cmake` by covering tests that need inline source bodies instead of the shared `CurlTests.c` scaffold.

## Risks
Some results are heuristic rather than empirical, especially the early platform-based `HAVE_GETADDRINFO_THREADSAFE` assignments. Inline source snippets depend on exact standards macros and header behavior, so compiler defaults can influence outcomes.

## Test/Build Signals
This script directly generates configure-time capability signals. Its output variables are the build signals consumed downstream, and failures would usually appear as missing portability defines or incorrect feature assumptions.
