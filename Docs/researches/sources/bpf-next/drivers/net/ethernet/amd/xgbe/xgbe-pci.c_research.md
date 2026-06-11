# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-pci.c

Source group: `group-002389-366a1cd61207`
Grouped report: `Docs/researches/groups/group-002389-366a1cd61207_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-pci.c`
- Purpose: PCI bus binding layer for v2/v3 devices, handling BAR mapping, device/port property discovery, IRQ vector allocation, netdev bring-up, suspend/resume, and variant selection.
- Important symbols: `xgbe_pci_probe`, `xgbe_config_multi_msi`, `xgbe_config_irqs`, `xgbe_pci_suspend`, `xgbe_pci_resume`, version tables `xgbe_v3`/`xgbe_v2a`/`xgbe_v2b`, and `xgbe_pci_table`.
- Dependencies/config: uses PCI managed resource APIs, AMD SMN access for some XPCS v3 cases, XP property registers for queue/fifo/port data, and `pdata->vdata` variant flags.
- Integration role: translates PCI resources and hardware properties into populated `xgbe_prv_data`, then hands off to shared core setup in `xgbe_config_netdev`.
- Risks: many behaviors depend on hardware property registers and host-bridge identity; wrong `xpcs_window_*` setup would break indirect PCS access. Suspend/resume must coordinate with interrupt quiescing and PHY low-power writes to avoid register access races.
- Study notes: interrupt model prefers multi-vector MSI/MSI-X and falls back to one shared interrupt; device variants tweak workaround flags at probe time based on root AMD device ID, not just NIC PCI ID.
