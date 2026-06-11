# Research: sources/bpf-next/net/bridge/netfilter/ebt_pkttype.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_pkttype.c`
Purpose: minimal ebtables match on `skb->pkt_type`.

Important symbols/configuration: `ebt_pkttype_mt()` compares packet type and applies `invert`; `ebt_pkttype_mt_check()` only validates invert is 0 or 1.

Dependencies and integration: xtables bridge match `"pkttype"`; depends on `skb->pkt_type` having already been classified by earlier stack stages or MAC NAT targets.

Risks: semantics are only as stable as packet-type propagation through bridge/NAT paths; several targets in this directory explicitly rewrite `pkt_type`, so rule ordering matters.

Study notes: small file but useful for understanding why DNAT/redirect targets bother updating `pkt_type`.
