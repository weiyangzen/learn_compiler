# Research: sources/bpf-next/net/netfilter/nft_fib_netdev.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_fib_netdev.c`
Purpose: NFPROTO_NETDEV frontend for `"fib"` based on Ethernet protocol rather than nf family. Important symbols are `nft_fib_netdev_eval()` and its IPv6 gating through `ipv6_mod_enabled()`. Dependencies/integration: shares the generic FIB setup with `nft_fib.c`, then dispatches to IPv4/IPv6 backend route evaluators. Risks/study notes: unsupported/non-IP traffic yields `NFT_BREAK`, making it less terminal than the inet variant.
