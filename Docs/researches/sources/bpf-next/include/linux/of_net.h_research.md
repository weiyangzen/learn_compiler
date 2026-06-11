# Research: sources/bpf-next/include/linux/of_net.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/of_net.h`
- Tiny OF networking helper surface. It extracts PHY interface mode, MAC addresses, and associated net devices from DT.
- Important symbols/config: `of_get_phy_mode()`, `of_get_mac_address()`, `of_get_mac_address_nvmem()`, `of_get_ethdev_address()`, `of_find_net_device_by_node()`. Requires both `CONFIG_OF` and `CONFIG_NET`.
- Dependencies/integration: used in Ethernet/mac drivers to normalize common DT properties and NVMEM-backed MAC sourcing.
- Risks/study notes: all stubs return `-ENODEV`/`NULL`, so callers must usually treat missing OF support as non-fatal and continue with platform/default configuration.
