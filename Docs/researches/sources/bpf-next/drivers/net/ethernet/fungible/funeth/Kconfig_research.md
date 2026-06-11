# Research: sources/bpf-next/drivers/net/ethernet/fungible/funeth/Kconfig

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/Kconfig`
- Purpose: Kconfig entry for the Fungible Ethernet driver.
- Important symbols/config: `FUN_ETH` depends on `PCI_MSI` and TLS device support state, selects `NET_DEVLINK` and `FUN_CORE`.
- Dependencies/integration: ensures the Ethernet driver is only built when MSI-X and the shared core are available.
- Risks/study notes: TLS dependency is expressed as `TLS && TLS_DEVICE || TLS_DEVICE=n`, so buildability varies with kernel crypto/TLS config.
