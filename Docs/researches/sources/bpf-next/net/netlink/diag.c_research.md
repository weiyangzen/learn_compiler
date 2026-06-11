# Research: sources/bpf-next/net/netlink/diag.c

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/netlink/diag.c`
Implements `AF_NETLINK` socket diagnostics via `sock_diag`, allowing dump of netlink sockets and selected per-socket metadata. It is read-only introspection code built around netlink core tables.

Key symbols: `sk_diag_fill()` builds `netlink_diag_msg`, `sk_diag_dump_groups()` and `sk_diag_put_flags()` export memberships/flags, `__netlink_diag_dump()` walks both the hashed socket table and the multicast-only list, and `netlink_diag_handler_dump()` starts multipart dumps through `netlink_dump_start()`. Flags mapped out include `NDIAG_FLAG_*` values derived from `netlink_sock` state.

Dependencies/integration: depends directly on `af_netlink.h`, `nl_table`, `nl_table_lock`, `rhashtable` walkers, and the generic dump framework in `af_netlink.c`. It registers itself as a `sock_diag_handler` for `AF_NETLINK`.

Risks/study notes: the two-pass enumeration matters because some multicast listeners are not hashed (`sk_hashed(sk)` check). Callback state uses `cb->args[]` with mixed meanings, so understanding resume behavior across multipart dumps is essential.
