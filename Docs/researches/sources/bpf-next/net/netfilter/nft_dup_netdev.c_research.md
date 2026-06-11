# Research: sources/bpf-next/net/netfilter/nft_dup_netdev.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_dup_netdev.c`
Purpose: implement netdev-family `"dup"` by duplicating packets to an output interface, with hardware offload support. Important symbols are `nft_dup_netdev_eval()`, the single source register `sreg_dev`, and offload plumbing through `nft_fwd_dup_netdev_offload(..., FLOW_ACTION_MIRRED, ...)`. Dependencies/integration: NFPROTO_NETDEV-only expression, relies on helper `nf_dup_netdev_egress()` and nft offload register state. Risks/study notes: behavior is intentionally minimal; correctness mostly lives in register parsing and downstream helper semantics.
