# Research: sources/bpf-next/net/netfilter/xt_mac.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_mac.c`
- Purpose: `mac` match on Ethernet source MAC.
- Key symbols: `mac_mt()` requires an Ethernet device, a set MAC header of at least `ETH_HLEN`, then compares `eth_hdr(skb)->h_source`.
- Dependencies/integration: only valid in ingress-ish hooks (`PRE_ROUTING`, `LOCAL_IN`, `FORWARD`) for IPv4 and IPv6.
- Risks/study notes: does not apply to non-Ethernet devices or packets with missing L2 header context.
