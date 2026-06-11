# Research: sources/bpf-next/net/netfilter/nft_masq.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_masq.c`
Purpose: NAT masquerade expression for IPv4, optionally IPv6 and inet families, with optional protocol port range registers. Important symbols are `nft_masq_validate()` enforcing NAT-chain/postrouting use, `nft_masq_eval()` building `nf_nat_range2`, and per-family expr registrations with distinct destroy hooks. Dependencies/integration: depends on conntrack netns refs, NAT masquerade helpers, and inet notifiers registered at module init. Risks/study notes: family-specific module registration/unregistration ordering matters, and port-range configuration is optional but only through registers.
