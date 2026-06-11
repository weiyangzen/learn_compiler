# Research: sources/bpf-next/net/netfilter/nft_chain_filter.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nft_chain_filter.c`
Registers the default `"filter"` chain type across families. Each family-specific hook wrapper initializes `nft_pktinfo` appropriately (`ipv4`, `ipv6`, `arp`, `inet`, `bridge`, `netdev`) before calling `nft_do_chain()`, and the NETDEV/INET ingress cases translate L2 protocol context into IP-aware pktinfo when possible. Integration is via `nft_register_chain_type()` plus a netdevice notifier for NETDEV/INET ingress chains that dynamically registers/unregisters per-device hook ops; risks/study notes: interface-name matching drives netdev hook attachment, rename handling is split into synthetic register/unregister events, and unsupported L2 protocols on inet ingress are accepted unchanged.
