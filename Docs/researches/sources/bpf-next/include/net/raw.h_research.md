# Research: sources/bpf-next/include/net/raw.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/raw.h`
- Purpose: internal support for IPv4 raw sockets: hash tables, lookup/match helpers, receive/error hooks, proc iteration, and raw-socket private state.
- Important symbols: `struct raw_hashinfo`, `raw_hashfunc`, `raw_hashinfo_init`, `raw_v4_match`, `raw_hash_sk`, `raw_unhash_sk`, `struct raw_sock`, `raw_sk_bound_dev_eq`.
- Dependencies: inet socket layer, protocol dispatch, netns hash mixing, ICMP, optional procfs.
- Integration role: used by raw IPv4 receive/demux paths and `/proc` introspection.
- Risks/study notes: hash table size is fixed at 256 buckets; `raw_sk_bound_dev_eq` behavior changes with `CONFIG_NET_L3_MASTER_DEV` and sysctl `raw_l3mdev_accept`.
