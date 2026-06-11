# Research: sources/bpf-next/net/netfilter/nft_reject.c

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_reject.c`
- Purpose: shared reject support code used by family-specific reject modules; it parses/dumps reject configuration and maps nftables ICMPX codes to protocol-specific ICMP/ICMPv6 codes.
- Important symbols: exported `nft_reject_policy`, `nft_reject_validate()`, `nft_reject_init()`, `nft_reject_dump()`, `nft_reject_icmp_code()`, `nft_reject_icmpv6_code()`.
- Dependencies/integration: exports GPL symbols consumed by other reject modules and uses `NFTA_REJECT_*` netlink attrs plus Linux ICMP/ICMPv6 constants.
- Risks: only three reject types are accepted; ICMPX code translation guards with `WARN_ON_ONCE` and falls back to a default unreachable code on bad input.
- Study notes: this file does not send packets itself; it is the shared parsing/translation layer for family-specific evaluators.
