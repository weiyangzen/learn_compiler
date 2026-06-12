# Research: sources/distcc/src/access.h

## Purpose
`access.h` is the small public contract for distccd's address-based access-control layer. It exposes the parsed-address type, the allow-list node structure, and the two entry points used by option parsing and connection filtering.

## Important APIs/Data Structures
- `dcc_address_t`: either a plain `struct in_addr` or a family-tagged union of `struct in_addr` and `struct in6_addr`, depending on `ENABLE_RFC2553`.
- `struct dcc_allow_list`: singly linked list node holding an address, mask, and `next` pointer.
- `dcc_parse_mask(...)`: declaration for textual allow-rule parsing.
- `dcc_check_address(...)`: declaration for comparing a client socket address against a parsed rule.

## Control Flow
There is no executable control flow in the header; it exists to standardize the data layout shared between option parsing, daemon policy setup, and connection-checking code.

## Dependencies
The header includes `config.h` and relies on consumers having the socket/address types visible. That dependency is implicit rather than self-contained because the file refers to `struct in_addr`, `struct in6_addr`, `sa_family_t`, and `struct sockaddr` without including the corresponding networking headers itself.

## Integration Points
`dopt.c` builds `struct dcc_allow_list` instances from command-line `--allow` and `--allow-private` rules, while daemon-side access checks use the same nodes with `dcc_check_address()`.

## Risks
Because networking types are not included directly here, successful compilation depends on include order in consumers. The compile-time shape of `dcc_address_t` also changes with `ENABLE_RFC2553`, so mismatched assumptions across modules would be dangerous.

## Test/Build Signals
The main build signal is whether all consumers compile cleanly with the expected networking headers already in scope. Functional testing should cover both IPv4-only and IPv4/IPv6 builds because the exposed type changes across those configurations.
