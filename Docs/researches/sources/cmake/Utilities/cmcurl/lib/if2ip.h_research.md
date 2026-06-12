# Research: sources/cmake/Utilities/cmcurl/lib/if2ip.h

## Purpose
`if2ip.h` declares internal helpers for IPv6 scope classification and interface-name-to-IP resolution.

## Important APIs/Data Structures
- IPv6 scope constants: `IPV6_SCOPE_GLOBAL`, `IPV6_SCOPE_LINKLOCAL`, `IPV6_SCOPE_SITELOCAL`, `IPV6_SCOPE_UNIQUELOCAL`, `IPV6_SCOPE_NODELOCAL`.
- `Curl_ipv6_scope(const struct sockaddr *sa)`: real declaration under `USE_IPV6`, otherwise a macro returning `0`.
- `if2ip_result_t`: result enum with `IF2IP_NOT_FOUND`, `IF2IP_AF_NOT_SUPPORTED`, and `IF2IP_FOUND`.
- `Curl_if2ip(...)`: interface lookup API, with extra IPv6 scope arguments only when `USE_IPV6` is enabled.
- An `__INTERIX` compatibility definition for `struct ifreq` and `SIOCGIFADDR`.

## Control Flow
- The header exposes one API whose signature changes with IPv6 support, so callers must compile against the same feature set as the implementation.
- The `Curl_ipv6_scope` fallback macro provides a zero-cost no-IPv6 behavior for callers that still reference the helper.

## Dependencies
- Requires `curl_setup.h`.
- Uses socket-related types such as `struct sockaddr`.
- Carries an OS-specific compatibility block for Interix/SFU environments.

## Integration Points
- Included by any code that wants to bind to a local interface or reason about IPv6 scope.
- The result enum gives callers a more nuanced outcome than a raw boolean, allowing them to distinguish missing interfaces from wrong-family interfaces when the platform implementation can tell.

## Risks
- Feature-dependent function signatures increase the risk of mismatched declarations across translation units if build flags drift.
- The embedded Interix compatibility definitions are legacy-oriented and easy to miss in modern maintenance.

## Test/Build Signals
- `USE_IPV6` changes both declarations and behavior.
- Successful builds on niche platforms depend on the legacy `__INTERIX` definitions matching system expectations.
- Useful validation targets are compile coverage across IPv4-only, IPv6-enabled, and legacy platform configurations.
