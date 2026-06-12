# Research: sources/cmake/Utilities/cmcurl/lib/curl_ldap.h
## Purpose
Declares the LDAP protocol descriptor and a small version-reporting helper for curl's LDAP support. It is a narrow protocol-registration header rather than a full LDAP API surface.

## Important APIs/Data Structures
The header exports `extern const struct Curl_protocol Curl_protocol_ldap;` and `void Curl_ldap_version(char *buf, size_t bufsz);`. No local structs are defined.

## Control Flow
There is no runtime logic here. The protocol table is defined elsewhere and consumed by curl's protocol dispatcher, while the version helper lets callers format human-readable capability/version strings.

## Dependencies
It relies on prior declarations of `struct Curl_protocol` from broader curl headers. The only concrete type requirement shown locally is `size_t`.

## Integration Points
Protocol registration code includes this header to add LDAP support to curl's protocol table. Build/version-reporting code can call `Curl_ldap_version()` to surface linked LDAP details.

## Risks
Because the header is declaration-only, mismatches between this contract and the actual LDAP implementation would only appear at link time. It also exposes no feature guards locally, so callers depend on build-system consistency.

## Test/Build Signals
The presence of the protocol symbol itself is the main build signal. Integration testing should confirm that LDAP protocol registration and version reporting are both available in intended builds.
