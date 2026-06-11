# Research: sources/bpf-next/net/ipv4/netfilter/nft_dup_ipv4.c

Source group: `group-004068-361cb26fc564`
Grouped report: `Docs/researches/groups/group-004068-361cb26fc564_research.md`

## `sources/bpf-next/net/ipv4/netfilter/nft_dup_ipv4.c`
- Purpose: nftables IPv4 `dup` expression implementation that duplicates a packet toward a gateway and optional egress device.
- Important symbols: `struct nft_dup_ipv4` stores source register indices for gateway address and device; `nft_dup_ipv4_eval()` reads those registers and calls `nf_dup_ipv4()`; `nft_dup_ipv4_init()` validates and binds registers from netlink attrs; `nft_dup_ipv4_dump()` serializes the expression state back to netlink.
- Dependencies/configuration: uses nftables expression registration, netlink attr policy (`NFTA_DUP_SREG_ADDR`, `NFTA_DUP_SREG_DEV`), and the IPv4 duplication helper from `nf_dup_ipv4.h`.
- Integration role: small expression module registered as `dup` for `NFPROTO_IPV4`.
- Risks: expression assumes register contents contain a valid `struct in_addr` and optional integer device index; no runtime validation beyond parser-time register sizing.
- Study notes: this is mostly nftables boilerplate. The data path is a single `nf_dup_ipv4()` call; the important part is how register-based parameters are wired.
