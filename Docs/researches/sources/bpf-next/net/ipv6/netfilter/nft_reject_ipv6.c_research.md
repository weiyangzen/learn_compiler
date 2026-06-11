# Research: sources/bpf-next/net/ipv6/netfilter/nft_reject_ipv6.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/netfilter/nft_reject_ipv6.c`
- Purpose: nftables IPv6 `reject` expression, delegating actual packet generation to the shared reject core.
- Important symbols/config: `nft_reject_ipv6_eval()` switches on `struct nft_reject.type`, supporting `NFT_REJECT_ICMP_UNREACH` and `NFT_REJECT_TCP_RST`.
- Integration role: emits the reply via `nf_send_unreach6()` or `nf_send_reset6()`, then unconditionally sets verdict to `NF_DROP`.
- Dependencies: nft generic reject init/dump/validate helpers and IPv6 reject helpers.
- Risks/study notes: almost all policy and encoding validation lives in shared nft reject helpers; this file is just the IPv6 family binding.
