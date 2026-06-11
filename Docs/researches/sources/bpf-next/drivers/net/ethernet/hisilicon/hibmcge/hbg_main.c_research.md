# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_main.c

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_main.c`
- Purpose: PCI driver entrypoint and netdev control plane for `hibmcge`.
- Important symbols: `hbg_probe()`/`hbg_shutdown()` and module init/exit; netdev ops (`hbg_net_open`, `hbg_net_stop`, MAC/rx-mode/MTU/stats/timeout handlers); `hbg_service_task()` runs delayed reset, NP-link repair, diagnose push, and periodic stats harvesting.
- Dependencies/integration: orchestrates PCI enable/MMIO mapping, `hbg_hw_init`, IRQ/MDIO/txrx/debugfs/ethtool init, MAC filter table management, and reset helper use; installs `NETIF_F_IP_CSUM|NETIF_F_IPV6_CSUM|NETIF_F_RXCSUM`.
- Risks/study notes: MAC filtering policy is purely unicast-table based and falls back to disabling filtering for promiscuous/overflow cases; service work is the main deferred-control hub; `hbg_net_change_mtu()` refuses changes while running, matching hardware reconfiguration constraints.
