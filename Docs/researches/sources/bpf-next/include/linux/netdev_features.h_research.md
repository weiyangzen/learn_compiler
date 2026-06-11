# Research: sources/bpf-next/include/linux/netdev_features.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/netdev_features.h`
- Purpose: canonical network device feature-bit definitions, masks, and helper iteration utilities.
- Important symbols: `netdev_features_t`, `NETIF_F_*_BIT` enum, feature macros, `find_next_netdev_feature()`, `for_each_netdev_feature`, masks like `NETIF_F_GSO_MASK`, `NETIF_F_CSUM_MASK`, `NETIF_F_ONE_FOR_ALL`, `NETIF_F_ALL_FOR_ALL`, `netdev_base_features()`.
- Dependencies/integration: used across net/core, drivers, ethtool, and upper/lower device feature negotiation; comments explicitly tie new bits to docs and feature string tables elsewhere.
- Risks/study notes: bit positions are ABI-adjacent because userspace tooling and feature string arrays depend on them. Group masks encode semantic propagation rules across stacked devices, so changing them affects inheritance and negotiation behavior system-wide.
