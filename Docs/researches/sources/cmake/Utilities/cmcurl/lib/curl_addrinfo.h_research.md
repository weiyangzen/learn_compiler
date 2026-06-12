# Research: sources/cmake/Utilities/cmcurl/lib/curl_addrinfo.h
## Purpose
Defines curl's internal, platform-neutral address-info structure and the conversion APIs around it. It is the type contract that lets connection code avoid depending directly on the system `struct addrinfo`.

## Important APIs/Data Structures
`struct Curl_addrinfo` stores flags, family, socket type, protocol, address length, canonical name, sockaddr pointer, and next pointer. The header declares allocation/translation helpers including `Curl_freeaddrinfo()`, `Curl_getaddrinfo_ex()`, `Curl_he2ai()`, `Curl_str2addr()`, IP-literal predicates, optional Unix-socket conversion, and optional port patching.

## Control Flow
There is no runtime implementation here, but the header defines multiple compile-time paths. If system `getaddrinfo` is available callers can use `Curl_getaddrinfo_ex()`; if not thread-safe or not available, fallback conversion from `hostent` remains exposed.

## Dependencies
It includes `curl_setup.h` and conditionally system socket headers, ensuring the struct can name `sockaddr`, `hostent`, and `addrinfo` types. The API also depends on standard integer and socket-family definitions from platform headers.

## Integration Points
Resolver code, literal-address parsing, and connection setup all consume this header. The design choice to always use `Curl_addrinfo` internally means even successful system resolver results are copied into this format.

## Risks
The interface exposes several feature-dependent entry points, so callers must compile against the same macro set as the implementation. The `Curl_addrinfo_set_port` macro becoming a no-op in some builds is particularly important because callers may assume port mutation always happens.

## Test/Build Signals
The header surface changes with `HAVE_GETADDRINFO`, `HAVE_GETADDRINFO_THREADSAFE`, `USE_UNIX_SOCKETS`, `CURL_MEMDEBUG`, and `USE_RESOLVE_ON_IPS`. Those guards are the main build signals and should be reflected in matrix testing.
