# Research: sources/bpf-next/net/netfilter/utils.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/utils.c`
- Purpose: shared netfilter utility layer for checksum validation/recomputation, family-dispatched routing, and IPv6 hop-by-hop length checking.
- Key symbols: `nf_ip_checksum`, `nf_ip6_checksum`, partial variants, `nf_checksum[_partial]`, `nf_route`, `nf_ip6_check_hbh_len`.
- Dependencies: skb checksum state machine (`CHECKSUM_COMPLETE/NONE/UNNECESSARY`), IPv4/IPv6 pseudo-header helpers, `nf_ip_route`/`nf_ip6_route`.
- Integration role: exported helpers are used by other netfilter modules needing protocol checksum verification or route lookup without duplicating family switches.
- Risks/study notes: checksum helpers mutate `skb->csum` and `skb->ip_summed`; `nf_ip6_check_hbh_len()` only validates lengths/Jumbo TLV and intentionally skips actual HBH processing.
