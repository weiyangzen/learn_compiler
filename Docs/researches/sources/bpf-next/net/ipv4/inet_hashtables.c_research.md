# Research: sources/bpf-next/net/ipv4/inet_hashtables.c

Source group: `group-004065-7d98b028d420`
Grouped report: `Docs/researches/groups/group-004065-7d98b028d420_research.md`

## `sources/bpf-next/net/ipv4/inet_hashtables.c`
- Purpose: generic INET bind/listen/established hash-table management, listener lookup, reuseport selection, source-port binding for connect, and per-net hash allocation.
- Important symbols: `inet_ehashfn()` / `sk_ehashfn()` compute established-hash keys; `inet_bind_bucket_create()` / `inet_bind2_bucket_create()` manage port and port+local-address buckets; `inet_bind_hash()` and `inet_put_port()` attach/detach sockets from bind tables.
- Lookup paths: `__inet_lookup_listener()` searches `lhash2` with exact local address then `INADDR_ANY`, optionally after BPF `sk_lookup`; `__inet_lookup_established()` searches the nulls-based ehash with retry-on-move logic.
- Connect path: `__inet_hash_connect()` implements ephemeral port selection with RFC 6056-style perturbation, parity selection, reserved-port skipping, established-socket collision checks, and bind2 bucket creation before final ehash insertion.
- Dependencies and integration: tied to `inet_connection_sock`, reuseport infrastructure, BPF socket lookup, IPv6 hash helpers, local-port-range logic, time-wait recycling, and per-net `inet_hashinfo`.
- Risks: correctness depends on RCU/nulls-list restart rules, bind-hash plus bind2 lock ordering, sentinel `fastreuse == -1` state for connect-bound buckets, and careful rollback when late allocation fails after partial hash insertion.
- Study notes: this file is the address/port indexing core for both passive and active IPv4/IPv6 transport sockets; the `bhash2` split is especially important for address-sensitive bind conflict handling and later source-address updates.
