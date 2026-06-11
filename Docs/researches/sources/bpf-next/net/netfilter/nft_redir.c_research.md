# Research: sources/bpf-next/net/netfilter/nft_redir.c

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_redir.c`
- Purpose: implements the nftables `redir` NAT expression for IPv4, IPv6, and inet families, optionally redirecting to a protocol port range.
- Important symbols: `struct nft_redir`, `nft_redir_validate()`, `nft_redir_init()`, `nft_redir_eval()`, per-family expr types `nft_redir_{ipv4,ipv6,inet}_type`.
- Dependencies/integration: depends on NAT/conntrack namespace references (`nf_ct_netns_get/put`), redirect helpers `nf_nat_redirect_ipv4/ipv6()`, NAT hook validation, and `NFTA_REDIR_*` netlink attributes.
- Risks: `nft_redir_init()` sets `NF_NAT_RANGE_PROTO_SPECIFIED` when proto regs are present, then later overwrites `priv->flags` if `NFTA_REDIR_FLAGS` exists, which can drop that bit; only PREROUTING and LOCAL_OUT NAT hooks are allowed.
- Study notes: eval builds `struct nf_nat_range2` from registers at runtime, so port selection is data-driven. Family registration is split so module init/unwind has three separate code paths.
