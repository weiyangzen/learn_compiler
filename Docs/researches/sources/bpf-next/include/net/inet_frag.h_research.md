# Research: sources/bpf-next/include/net/inet_frag.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/inet_frag.h`
- Purpose: generic fragment-queue infrastructure shared by IPv4/IPv6 reassembly users.
- Important symbols: `struct fqdir`, `inet_frag_queue`, `inet_frags`, fragment flags, v4/v6 compare keys, memory-accounting helpers, reassembly APIs, and `ip_frag_ecn_table`.
- Dependencies/integration: uses rhashtable, rbtrees, timers, refcounts, per-net directories, and skb drop reasons.
- Risks/study notes: fragmentation state mixes hash-table lifetime, RCU destruction, per-queue locks, and global memory thresholds; ECN aggregation across fragments is explicit and protocol-neutral.
