# Research: sources/bpf-next/net/ipv4/raw_diag.c

Source group: `group-004068-361cb26fc564`
Grouped report: `Docs/researches/groups/group-004068-361cb26fc564_research.md`

## `sources/bpf-next/net/ipv4/raw_diag.c`
- Purpose: SOCK_DIAG support for raw IPv4/IPv6 sockets, including lookup, dump, and optional destroy.
- Important symbols: `raw_get_hashinfo()` selects v4/v6 hash table; `raw_lookup()` adapts `inet_diag_req_v2` into raw-socket tuple matching; `raw_sock_get()` scans hash buckets and takes a reference; `raw_diag_dump_one()` and `raw_diag_dump()` emit diag messages; `raw_diag_get_info()` fills queue metrics; `raw_diag_handler` registers protocol `IPPROTO_RAW`; `__check_inet_diag_req_raw()` enforces layout compatibility between request structs.
- Dependencies/configuration: depends on inet_diag core, raw socket hash tables (`raw_v4_hashinfo`, optionally `raw_v6_hashinfo`), and optional `CONFIG_INET_DIAG_DESTROY`.
- Integration role: exposes raw socket state to `NETLINK_SOCK_DIAG` consumers and can destroy matching sockets when enabled.
- Risks: `raw_sock_get()` linearly scans all raw buckets; request ABI compatibility depends on the exact struct layout checked by `BUILD_BUG_ON`; filtering semantics differ for IPv4 and IPv6 through separate match helpers.
- Study notes: the aliasing of `inet_diag_req_v2.pad` as `sdiag_raw_protocol` is the key compatibility trick; the compile-time layout assertions are there to make that safe.
