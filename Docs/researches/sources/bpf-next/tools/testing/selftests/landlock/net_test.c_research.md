# Research: sources/bpf-next/tools/testing/selftests/landlock/net_test.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/net_test.c`
- Purpose: exhaustive Landlock network selftest covering TCP bind/connect restrictions, AF_UNSPEC behavior, rule layering, audit logging, mixed FS+net rules, privileged/ephemeral ports, and protocol-family edge cases.
- Key symbols: `set_service()` builds `service_fixture` addresses; `setup_loopback()` creates a private netns and brings `lo` up; `test_bind_and_connect()` is the main reusable scenario runner; `is_restricted()` only treats TCP/stream IPv4/IPv6 as scope of `TCP_SANDBOX`.
- Configuration surface: many `FIXTURE_VARIANT_ADD(...)` entries span IPv4/IPv6/UNIX, TCP/UDP/MPTCP, and sandbox/no-sandbox combinations; `sock_port_start`, `backlog`, and `ACCESS_ALL` drive repeatable port and access selection.
- Dependencies: Linux Landlock UAPI (`landlock_ruleset_attr`, `landlock_net_port_attr`), socket syscalls, helpers from `common.h`/`audit.h` such as `enforce_ruleset()`, `set_unix_address()`, capability toggling, and audit matching.
- Integration role: validates kernel semantics for `LANDLOCK_ACCESS_NET_BIND_TCP`/`CONNECT_TCP`, including ABI details like host-endian port encoding, invalid `addrlen`, AF_UNSPEC disconnect semantics, and domain stacking.
- Risks/study notes: tests are errno-sensitive and environment-sensitive (netns, loopback, privileged port behavior, endianness). `binded` naming and some comments are inconsistent but logic is explicit. Good entry points for study are `test_bind_and_connect()`, `bind_unspec`, `connect_unspec`, `tcp_layers.*`, and audit fixtures.
