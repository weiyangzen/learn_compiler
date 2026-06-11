# Research: sources/bpf-next/net/bridge/netfilter/ebt_dnat.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_dnat.c`
Purpose: ebtables target for destination MAC translation on bridged frames.

Important symbols/configuration: `ebt_dnat_tg()` makes skb writable, rewrites `eth_hdr(skb)->h_dest`, and recomputes `skb->pkt_type` based on multicast/broadcast/host-otherhost semantics; `ebt_dnat_tg_check()` constrains valid tables/hooks to `"nat"` prerouting/local-out or `"broute"` brouting.

Dependencies and integration: uses `br_port_get_rcu()` and `br->dev` to detect bridge-local destination behavior in prerouting; registered as xtables target `"dnat"`.

Risks: packet type recomputation is subtle and hook-dependent; wrong hook/table placement would break semantics, hence the strict checker; assumes ingress device is a bridge port in prerouting when dereferencing `br_port_get_rcu()`.

Study notes: this is L2 DNAT, not IP DNAT. The main side effect after MAC rewrite is correct `pkt_type` classification for later consumers.
