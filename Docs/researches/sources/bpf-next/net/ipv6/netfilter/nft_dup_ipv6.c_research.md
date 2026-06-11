# Research: sources/bpf-next/net/ipv6/netfilter/nft_dup_ipv6.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/netfilter/nft_dup_ipv6.c`
- Purpose: nftables IPv6 `dup` expression wrapper around `nf_dup_ipv6()`.
- Important symbols/config: private data `struct nft_dup_ipv6 { u8 sreg_addr; u8 sreg_dev; }`; netlink attributes `NFTA_DUP_SREG_ADDR` and optional `NFTA_DUP_SREG_DEV`.
- Integration role: `nft_dup_ipv6_eval()` reads an IPv6 gateway address and optional output interface index from nft registers and calls the shared duplication core.
- Dependencies: nft register parsing/dumping, nft expression registration, shared IPv6 dup helper.
- Risks/study notes: policy marks both attrs as `NLA_U32`, but `sreg_addr` is parsed as a register containing `sizeof(struct in6_addr)` bytes; the attribute encodes a register selector, not raw address payload.
