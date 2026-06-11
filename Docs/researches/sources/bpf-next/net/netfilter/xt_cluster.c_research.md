# Research: sources/bpf-next/net/netfilter/xt_cluster.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_cluster.c`
- Purpose: `cluster` match performing deterministic node selection from conntrack tuple hash for active-active clusters.
- Key symbols: IPv4/IPv6 source-hash helpers, `xt_cluster_hash()`, multicast-packet-type fixup in `xt_cluster_mt()`, conntrack dependency in check/destroy.
- Dependencies: conntrack tuples, `jhash`, `reciprocal_scale`, packet family helpers.
- Integration role: lets each node accept only its hashed share of connections while all nodes observe traffic.
- Risks/study notes: match mutates `skb->pkt_type` for multicast-MAC/unicast-IP edge case, which is unusual for a match; relies on conntrack visibility and optional master connection hashing.
