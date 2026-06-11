# Research: sources/bpf-next/net/netfilter/nf_dup_netdev.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_dup_netdev.c`
- Purpose: packet forward/duplicate support for netdevice hooks and nftables offload, including actual egress transmit and flow-rule offload encoding.
- Important symbols/config: `nf_do_netdev_egress()`, `nf_fwd_netdev_egress()`, `nf_dup_netdev_egress()`, `nft_fwd_dup_netdev_offload()`.
- Dependencies/integration: depends on nftables packet context, device lookups, recursion tracking via `nf_get_nf_dup_skb_recursion()`, and flow action construction for hardware offload.
- Risks/study notes: ingress duplication may need to restore the MAC header with `skb_push()`. Missing devices free or drop the skb depending on move vs clone semantics. Offload path takes a device reference that `nft_flow_rule_destroy()` later releases.
