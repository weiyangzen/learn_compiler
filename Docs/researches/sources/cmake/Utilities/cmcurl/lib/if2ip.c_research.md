# Research: sources/cmake/Utilities/cmcurl/lib/if2ip.c

## Purpose
`if2ip.c` resolves a local interface name to an IP address string and classifies IPv6 address scope. It supports bind-local and FTP-related code paths that need to turn an interface selection into a concrete source address.

## Important APIs/Data Structures
- `Curl_ipv6_scope(const struct sockaddr *sa)`: classifies an IPv6 address as global, link-local, site-local, unique-local, or node-local.
- `Curl_if2ip(...)`: maps an interface name to a textual IP address and returns an `if2ip_result_t` describing success, missing interface, or unsupported address family.
- Platform branches:
  - `getifaddrs()` implementation when `HAVE_GETIFADDRS` is present
  - `ioctl(SIOCGIFADDR)` implementation when available
  - fallback stub that always returns `IF2IP_NOT_FOUND`

## Control Flow
- `Curl_ipv6_scope()` inspects the raw IPv6 bytes to classify ULA, link-local, site-local, and loopback/node-local addresses before defaulting to global.
- In the `getifaddrs()` path, `Curl_if2ip()` iterates interfaces, matches by family and name, and for IPv6 enforces scope compatibility with the remote address scope. If a local scope ID is provided and supported by the platform, it must match as well.
- When an interface address qualifies, the function converts it to text with `curlx_inet_ntop()`, appends `%scopeid` for IPv6 scoped addresses when needed, and returns `IF2IP_FOUND`.
- If the interface exists but lacks an address for the requested family or scope, the function returns `IF2IP_AF_NOT_SUPPORTED`.
- The ioctl path is IPv4-only. It creates a dummy socket, populates `ifreq`, calls `SIOCGIFADDR`, converts the resulting address to text, and cannot distinguish between "interface missing" and "family not supported".

## Dependencies
- Heavy platform-header usage: networking, ioctls, ifaddrs, and socket APIs vary by OS.
- Uses `curlx/inet_ntop.h` and the declarations from `if2ip.h`.

## Integration Points
- Serves local interface binding and FTP features that need to convert a user-provided interface name into a source IP literal.
- IPv6 scope classification is reused to ensure local-interface selection matches the remote target's scope requirements.

## Risks
- Behavior is platform-dependent and feature-dependent; the IPv4 ioctl fallback is much less expressive than the `getifaddrs()` path.
- Scope matching can exclude candidate IPv6 addresses in ways that are correct but surprising to callers who only think in terms of interface names.
- The fallback stub compiles cleanly but provides no functionality, so runtime capability depends strongly on platform support macros.

## Test/Build Signals
- The file is compiled only when bind-local or FTP support is relevant; otherwise these helpers may not be used.
- Strong validation signals include IPv6 scope classification, interface-not-found vs family-not-supported distinction on `getifaddrs()` platforms, and proper `%scopeid` suffix emission.
