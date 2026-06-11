# Research: sources/bpf-next/net/netfilter/nft_chain_route.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nft_chain_route.c`
Registers the `"route"` chain type for local-out rerouting decisions. IPv4 and IPv6 hooks snapshot routing-relevant header fields and skb mark, run `nft_do_chain()`, and call `ip_route_me_harder()`/`nf_ip6_route_me_harder()` if accepted packets were modified in ways that require route recomputation. Integration is local-out only for IPv4/IPv6/inet; risks/study notes: the file’s main semantic value is post-evaluation reroute detection, so changes to compared fields directly affect routing correctness.
