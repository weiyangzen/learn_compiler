# Research: sources/cmake/Utilities/cmcurl/lib/curl_addrinfo.c
## Purpose
Provides curl's internal `Curl_addrinfo` abstraction and converters from system address APIs, raw IP strings, and Unix socket paths. The goal is to normalize platform differences so the rest of libcurl can work with one address-list representation.

## Important APIs/Data Structures
Key functions are `Curl_freeaddrinfo()`, `Curl_getaddrinfo_ex()`, `Curl_he2ai()`, `Curl_str2addr()`, `Curl_is_ipv4addr()`, `Curl_is_ipaddr()`, `Curl_unix2addr()`, and `Curl_addrinfo_set_port()`. The central data structure is `struct Curl_addrinfo`, which mirrors `addrinfo` fields plus in-object storage for sockaddr data and optional canonical names.

## Control Flow
`Curl_getaddrinfo_ex()` delegates to the system resolver, filters unsupported or malformed entries, deep-copies acceptable ones into a `Curl_addrinfo` chain, then frees the original system list. Fallback paths build equivalent chains from `hostent` or parsed literal addresses. Utility routines detect IP literals and patch ports into already-built address lists when platform bugs require it.

## Dependencies
The file depends on system networking headers, `curl_addrinfo.h`, `fake_addrinfo.h`, and `curlx/inet_pton.h`. It also conditionally integrates with fake/lwIP resolver paths and memory-debug logging hooks.

## Integration Points
This module is the bridge between DNS resolution code and connection establishment. Anything in curl that resolves hosts, handles pre-resolved IP literals, or uses Unix domain sockets will consume `Curl_addrinfo` chains from here and free them with `Curl_freeaddrinfo()`.

## Risks
The code has many platform branches, so correctness depends on careful address-size checks and family handling. Deep-copying address data into a custom layout avoids aliasing issues but makes allocation failures and partial-chain cleanup important. The iOS/macOS port-fix routine is another platform-specific branch that can diverge from normal resolver behavior.

## Test/Build Signals
Feature macros strongly shape behavior: `HAVE_GETADDRINFO`, `HAVE_GETADDRINFO_THREADSAFE`, `USE_IPV6`, `USE_UNIX_SOCKETS`, `USE_FAKE_GETADDRINFO`, `USE_LWIPSOCK`, and `USE_RESOLVE_ON_IPS`. Memory-debug builds also wrap `getaddrinfo`/`freeaddrinfo`, which is a clear signal for trace-based tests.
