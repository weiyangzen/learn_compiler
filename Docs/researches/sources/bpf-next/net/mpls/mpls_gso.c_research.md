# Research: sources/bpf-next/net/mpls/mpls_gso.c

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mpls/mpls_gso.c`
- Purpose: MPLS generic segmentation offload support for unicast and multicast MPLS Ethernet protocol types.
- Important symbols/config: `mpls_gso_segment()` unwraps the outer MPLS label stack, segments the inner packet with device `mpls_features`, then re-prepends the MPLS/MAC headers onto each produced segment.
- Dependencies: requires inner network header state (`skb_inner_network_header_was_set()`), generic GSO helpers (`skb_mac_gso_segment()`), and `skb_gso_error_unwind()` for rollback.
- Integration role: registers `packet_offload` handlers for `ETH_P_MPLS_UC` and `ETH_P_MPLS_MC` at module init; soft dependency is referenced by MPLS IP tunnel module.
- Risks/study notes: segmentation fails fast if inner header bookkeeping is missing or MPLS header length is not a positive multiple of `MPLS_HLEN`; correctness depends on preserving MAC header offsets and protocol fields across unwind/rewrap.
