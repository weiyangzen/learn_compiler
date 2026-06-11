# Research: sources/bpf-next/net/netfilter/xt_pkttype.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_pkttype.c`
- Purpose: `pkttype` match over L2 packet type.
- Key symbols: `pkttype_mt()` normally uses `skb->pkt_type`, but remaps `PACKET_LOOPBACK` into multicast/broadcast heuristically based on L3 destination and family.
- Dependencies/integration: family-agnostic registration.
- Risks/study notes: loopback special-casing means behavior is not a direct exposure of `skb->pkt_type`.
