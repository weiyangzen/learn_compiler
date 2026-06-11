# Research: sources/bpf-next/include/net/netfilter/nft_reject.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nft_reject.h`
Provides the nftables reject expression interface, including the small private `struct nft_reject`, netlink policy exposure, and family-specific ICMP/ICMPv6 code validators. Integration is straightforward with nftables expression parsing, and the main correctness point is matching reject type and code to the active protocol family.
