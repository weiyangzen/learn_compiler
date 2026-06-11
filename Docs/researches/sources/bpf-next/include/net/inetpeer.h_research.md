# Research: sources/bpf-next/include/net/inetpeer.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/inetpeer.h`
- Purpose: peer cache for persistent per-destination metrics and ICMP rate-limiting state.
- Important symbols: `struct inetpeer_addr`, `inet_peer`, `inet_peer_base`, address setters/getters for v4/v6, lookup/put helpers, rate-limit helper, and tree invalidation.
- Dependencies/integration: uses rbtrees, seqlocks, refcounts, RCU, IPv6 address types, and route metric arrays.
- Risks/study notes: the key is a family-tagged union compared wordwise; `rid` shares storage with `rcu_head`, so users must respect the “queued for deletion” comment.
