# Research: sources/bpf-next/net/netfilter/nft_rt.c

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_rt.c`
- Purpose: implements the `rt` expression that reads routing metadata such as nexthop, TCP MSS, classid, or XFRM presence into nft registers.
- Important symbols: `struct nft_rt`, `get_tcpmss()`, `nft_rt_get_eval()`, `nft_rt_get_init()`, `nft_rt_validate()`, `nft_rt_type`.
- Dependencies/integration: depends on `skb_dst()`, IPv4/IPv6 route helpers, `nf_route()`, config-gated keys `CONFIG_IP_ROUTE_CLASSID` and `CONFIG_XFRM`, and netlink attrs `NFTA_RT_*`.
- Risks: evaluation breaks if `skb_dst()` is absent; supported key set changes with kernel config; `TCPMSS` is hook-restricted because it depends on meaningful routing/MTU context.
- Study notes: `get_tcpmss()` compares the current dst MTU with a reverse-route MTU estimate and returns `TCP_MSS_DEFAULT` on out-of-range results, so the value is defensive rather than a raw header field.
