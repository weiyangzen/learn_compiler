# Research: sources/bpf-next/include/net/netfilter/nf_conntrack.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack.h`
Purpose: central public/internal definition header for netfilter connection tracking objects and helpers. Important symbols include per-protocol private unions, per-net conntrack state, `struct nf_conn`, tuple/zone/net helpers, lookup/get/put/refresh/kill/allocation APIs, timeout checks, hash-table accessors, and per-net ID accessors. Dependencies are deep across netns, tuple/L4proto headers, NAT/options/config guards; integration role is the backbone shared by conntrack core, helpers, NAT, BPF, and ancillary features. Risks/study notes: refcount ownership via skb `_nfct` is subtle and documented inline; many fields are config-conditional; expiration logic depends on confirmed/dying ordering and memory barriers.
