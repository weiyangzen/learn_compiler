# Research: sources/bpf-next/net/netfilter/nft_exthdr.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_exthdr.c`
Purpose: parse or mutate protocol extension/header options across IPv6, IPv4 options, TCP options, SCTP chunks, and optionally DCCP options. Important symbols are the family/protocol-specific eval/init ops selected by `nft_exthdr_select_ops()`, helper scanners like `ipv4_find_option()` and `nft_tcp_header_pointer()`, and TCP mutators `nft_exthdr_tcp_set_eval()` / `_strip_eval()`. Dependencies/integration: tied to skb header access/writability, checksum fixups, protocol parsers like `ipv6_find_hdr()`, and netlink flags such as `NFT_EXTHDR_F_PRESENT`. Risks/study notes: many packet-shape edge cases lead to `NFT_BREAK` or `NF_DROP`; TCP option mutation rules are narrow by design, and DCCP matching is explicitly deprecated for removal in 2027.
