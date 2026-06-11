# Research: sources/bpf-next/net/netfilter/nft_nat.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_nat.c`
Purpose: generic SNAT/DNAT expression using register-supplied address/port ranges, including optional NETMAP behavior. Important symbols are `nft_nat_setup_addr()`, `_proto()`, `_netmap()`, `nft_nat_eval()`, and validation that ties NAT type to legal hooks and NAT chains. Dependencies/integration: requires conntrack/NAT, supports family-specific address widths and an inet-family wrapper that only acts when packet family matches configured family. Risks/study notes: init enforces family/address compatibility tightly; NETMAP rewrites range endpoints from packet addresses, so understanding bitmask composition is key.
