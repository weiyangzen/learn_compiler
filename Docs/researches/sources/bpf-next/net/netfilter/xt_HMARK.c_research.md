# Research: sources/bpf-next/net/netfilter/xt_HMARK.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_HMARK.c`
- Purpose: `HMARK` target computing `skb->mark` from packet or conntrack tuple hashes for load distribution/sharding.
- Key symbols: `struct hmark_tuple`, `hmark_ct_set_htuple()`, IPv4/IPv6 packet tuple extractors, `hmark_hash()`, `hmark_tg_check()`.
- Dependencies: conntrack optional path, IPv6 header walking, ICMP error inner-header extraction, `jhash`, `reciprocal_scale`.
- Integration role: mark producer for later routing, queueing, or cluster policies.
- Risks/study notes: ordering normalizes src/dst and ports to make hash direction-insensitive; fragments and ICMP/ICMPv6 intentionally lose L4 entropy; flag combinations around SPI vs ports are tightly validated.
