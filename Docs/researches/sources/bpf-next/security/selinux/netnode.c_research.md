# Research: sources/bpf-next/security/selinux/netnode.c

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/netnode.c`
Purpose: caches policy-derived SIDs for network node addresses to avoid per-packet policy lookups.

Important symbols/configuration: combined IPv4/IPv6 hash table with `SEL_NETNODE_HASH_SIZE` buckets and per-bucket eviction limit `SEL_NETNODE_HASH_BKT_LIMIT`; `sel_netnode_sid()` is the RCU fast path and `_slow()` resolves via `security_node_sid()` before caching.

Dependencies/integration: uses `netnode_security_struct` from `objsec.h`, IPv4/IPv6 helpers, and the central policy service; initialized and flushed via init/reload flows.

Risks/study notes: bucket overflow evicts tail entries instead of resizing, so hot-collision workloads can thrash; hashing only the last IPv6 32 bits is cheap but collision-prone; like other caches, allocation failure degrades performance rather than correctness.
