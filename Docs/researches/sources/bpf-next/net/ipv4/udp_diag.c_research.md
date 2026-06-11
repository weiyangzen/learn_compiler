# Research: sources/bpf-next/net/ipv4/udp_diag.c

Source group: `group-004075-cf2315678ed1`
Grouped report: `Docs/researches/groups/group-004075-cf2315678ed1_research.md`

## `sources/bpf-next/net/ipv4/udp_diag.c`
- Purpose and role: SOCK_DIAG/inet_diag support for enumerating, querying, and optionally destroying UDP sockets over netlink.
- Important symbols and dependencies: `udp_diag_dump()`, `udp_diag_dump_one()`, `udp_diag_get_info()`, optional `udp_diag_destroy()`, lookup through `__udp4_lib_lookup()`/`__udp6_lib_lookup()`, and formatting via `inet_sk_diag_fill()`.
- Risks and study notes: dump walks primary UDP hash buckets under per-bucket locks, so iteration state in `cb->args[]` matters; single-socket lookup uses historical src/dst conventions noted in comments; destruction is gated by socket cookies and `CONFIG_INET_DIAG_DESTROY`.
