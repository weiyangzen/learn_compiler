# Research: sources/bpf-next/net/netfilter/nft_fwd_netdev.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_fwd_netdev.c`
Purpose: implement netdev-family forwarding, either simple redirect to an output ifindex or neighbor-assisted L3 forwarding using a destination address register. Important symbols are `nft_fwd_netdev_eval()`, `nft_fwd_neigh_eval()`, `nft_fwd_select_ops()`, and offload support for the simple redirect path. Dependencies/integration: neighbor mode touches IPv4 TTL / IPv6 hop-limit, RCU device lookup, recursion limiting via `nf_dup_skb_recursion`, and `neigh_xmit()`. Risks/study notes: neighbor forwarding can drop for many packet/headroom/protocol reasons; simple redirect sets `NF_STOLEN`, while unsupported cases typically `NFT_BREAK`.
