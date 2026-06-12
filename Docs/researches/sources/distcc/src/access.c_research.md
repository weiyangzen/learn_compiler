# Research: sources/distcc/src/access.c

## Purpose
`access.c` implements distccd's IP-based allow-list matching. It parses `HOST/BITS` specifications into normalized address-plus-mask pairs and checks client socket addresses against those rules.

## Important APIs/Data Structures
- `dcc_parse_mask(const char *spec, dcc_address_t *value, dcc_address_t *mask)`: parses a textual allow rule into binary address and mask values.
- `dcc_check_address(const struct sockaddr *client, const dcc_address_t *value, const dcc_address_t *mask)`: returns success or `EXIT_ACCESS_DENIED` for a client address.
- Internal helpers `split_mask`, `set_allones`, `set_mask_inet`, `set_mask_inet6`, `check_address_inet`, and `check_address_inet6` implement the parsing and masked comparison logic.
- `dcc_address_t` is compile-time shaped by `ENABLE_RFC2553`: IPv4-only without RFC2553, or family-tagged IPv4/IPv6 with it.

## Control Flow
`dcc_parse_mask()` splits the incoming string at `/`, resolves the host part with `inet_aton` or `getaddrinfo`, computes a full-width or prefix mask, and returns an exit code on parse failure. `dcc_check_address()` dispatches by runtime socket family, handles IPv4-mapped IPv6 addresses when RFC2553 support is enabled, and performs masked comparisons with the stored rule.

## Dependencies
The file depends on standard socket and address APIs, `trace.h` logging, distcc exit-code constants, and the compile-time `ENABLE_RFC2553` feature switch.

## Integration Points
`dopt.c` uses `dcc_parse_mask()` to build `opt_allowed`. Daemon-side access-control code can then walk the linked list of parsed masks and call `dcc_check_address()` against accepted client sockets before serving jobs.

## Risks
The parser uses `atoi` for mask bits, so malformed suffixes are not strictly rejected beyond numeric range checks. IPv4 and IPv6 behavior diverges by compile-time configuration, which means semantics can change between builds. Address-family mismatches default to denial, which is safe but can surprise deployments using mixed address formats.

## Test/Build Signals
Important build signals are successful compilation in both RFC2553 and non-RFC2553 configurations. Runtime signals are trace lines showing `match` or `deny` decisions, plus explicit errors for unparseable addresses or invalid masks.
