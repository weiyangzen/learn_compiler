# Research: sources/bpf-next/net/ipv6/netfilter/ip6t_ipv6header.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6t_ipv6header.c`
Purpose: xtables match that checks for presence/combination of IPv6 extension headers.

Important symbols/configuration: `ipv6header_mt6` walks the extension-header chain, sets bitmasks like `MASK_HOPOPTS`, `MASK_ROUTING`, `MASK_FRAGMENT`, `MASK_AH`, `MASK_DSTOPTS`, `MASK_ESP`, `MASK_NONE`, `MASK_PROTO`, then compares against `ip6t_ipv6header_info` in exact or modeflag-driven matching modes; `ipv6header_mt6_check` validates hard-mode inversion encoding.

Dependencies: `nf_ip6_ext_hdr`, `skb_header_pointer`, IPv6 option/auth length helpers, xtables ABI.

Integration role: coarse header-presence filter, complementary to the more specific AH/frag/rt/hbh matches.

Risks: stops at `ESP` and `NEXTHDR_NONE` by design; malformed chains can set `hotdrop`; matching semantics differ between exact mode and masked mode.

Study notes: good entry point for understanding how the legacy matcher ecosystem distinguishes “header presence” from “header field content.”
