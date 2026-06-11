# Research: sources/bpf-next/net/netfilter/nft_chain_nat.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nft_chain_nat.c`
Registers nftables `"nat"` chain types for IPv4, IPv6, and inet families. `nft_nat_do_chain()` prepares pktinfo and delegates to `nft_do_chain()`, while each chain type wires the NAT hook mask and family-specific `ops_register`/`ops_unregister` callbacks into nf_nat. Integration role is narrow but important: it is the bridge between nftables base-chain semantics and conntrack NAT hook registration; study note: only supported families are compiled in, and the chain type itself adds no NAT logic beyond dispatch.
