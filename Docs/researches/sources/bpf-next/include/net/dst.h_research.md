# Research: sources/bpf-next/include/net/dst.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/dst.h`
Purpose: core protocol-independent destination-cache abstraction. Important symbols: `struct dst_entry`, metrics helpers, refcount/RCU helpers (`dst_hold`, `dst_release`, `dst_clone`, `skb_dst_force`), dispatch helpers (`dst_output`, `dst_input`, `dst_check`), neighbor/PMTU helpers, and XFRM lookup stubs. Dependencies/integration: foundational for IPv4/IPv6 routing, xfrm, lightweight tunnels, sk_buff dst attachment, and per-route metrics. Risks/study notes: the structure layout is performance-sensitive (`__rcuref` cacheline placement is enforced by `BUILD_BUG_ON`); `_metrics` packs pointer and flags into low bits, so copy-on-write rules are easy to break; skb dsts can be refcounted or `SKB_DST_NOREF`, which makes lifetime bugs particularly subtle.
