# Research: sources/cmake/Utilities/cmcurl/lib/amigaos.c

## Purpose
This file supplies Amiga-specific networking bootstrap and resolver shims for curl. It handles library/interface setup, cleanup, and platform-specific hostname resolution behavior that differs across AmigaOS variants and build modes.

## Important APIs/Data Structures
- `Curl_amiga_init` and `Curl_amiga_cleanup` are the main lifecycle hooks.
- On AmigaOS 4, `Curl_ipv4_resolve_r` replaces the normal IPv4 resolver when `CURLRES_AMIGA` is enabled.
- `Curl_amiga_select` wraps `WaitSelect` for AmiSSL builds to propagate `SIGINT`.
- Global state includes `__CurlISocket`, `SocketFeatures`, and on OS3 `SocketBase`.

## Control Flow
The file is split first by `__AMIGA__`, then by availability of BSD socket prototypes, then by AmigaOS flavor. On AmigaOS 4, initialization opens `bsdsocket.library`, acquires the main interface, probes whether thread-safe `gethostbyname_r` support exists, and registers cleanup with `atexit`. The resolver path then either uses `gethostbyname_r`, reopens `bsdsocket.library` inside worker-thread context when threaded resolution is active, or falls back to plain `gethostbyname`. On OS3, initialization opens the socket library, configures errno/log tags via `SocketBaseTags`, warns users when no TCP/IP stack is running, and hooks cleanup through `atexit` or `ADD2EXIT`.

## Dependencies
- Includes curl resolver helpers such as `Curl_he2ai` and `curl_addrinfo` conversion support.
- Depends heavily on Amiga system headers and APIs: `OpenLibrary`, `GetInterface`, `SocketBaseTags`, `WaitSelect`, and build-specific headers from `bsdsocket` or `amitcp`.
- Threaded-resolver behavior is conditioned by `USE_RESOLV_THREADED`.

## Integration Points
- Called during curl startup through `Curl_amiga_init()` from higher-level initialization code.
- Provides an alternate resolver entry point used by host resolution code under `CURLRES_AMIGA`.
- The select wrapper integrates with TLS/socket wait loops for AmiSSL-based builds.

## Risks
- Uses platform-global state and runtime feature probing, so initialization order and cleanup order matter.
- The threaded fallback that reopens `bsdsocket.library` is safe but more complex and easier to break than compile-time-fixed resolver logic.
- OS3 initialization mutates process-wide socket error handling pointers; failures here block all networking.

## Test/Build Signals
- Heavy compile-time branching (`__amigaos4__`, `USE_AMISSL`, `USE_RESOLV_THREADED`, `CURLRES_AMIGA`) shows this code is build-matrix sensitive.
- The explicit `CURLE_FAILED_INIT` returns and user-facing "No TCP/IP Stack running!" path are strong signals that startup failures are expected to surface early rather than degrade later.
