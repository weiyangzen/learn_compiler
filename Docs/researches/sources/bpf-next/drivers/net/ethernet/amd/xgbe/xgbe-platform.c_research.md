# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-platform.c

Source group: `group-002389-366a1cd61207`
Grouped report: `Docs/researches/groups/group-002389-366a1cd61207_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-platform.c`
- Purpose: platform/SoC bus binding layer for v1 devices, handling DT/ACPI resource discovery, clock acquisition, IRQ assignment, PHY companion device lookup, and suspend/resume.
- Important symbols: `xgbe_platform_probe`, `xgbe_get_phy_pdev`, `xgbe_of_get_phy_pdev`, `xgbe_acpi_support`, `xgbe_of_support`, static variant data `xgbe_v1`, and platform driver registration helpers.
- Dependencies/config: uses platform resources for XGMAC/XPCS/RXTX/SIR blocks, DT or ACPI properties for clocks and MAC/PHY configuration, and `phy-handle`/grouped-resource conventions.
- Integration role: bus-specific front-end for the older platform variant; after resource discovery it delegates to shared core logic via `xgbe_set_counts` and `xgbe_config_netdev`.
- Risks: probe logic depends on exact resource ordering, especially when PHY and MAC resources are grouped in one platform device. `xgbe_platform_probe` always assumes XGMAC and AN IRQs exist, and per-channel IRQ support is optional but property-driven.
- Study notes: unlike PCI, this path selects `xgbe_v1` only; PHY mode property must be `"xgmii"`; DMA coherency handling is derived from `device_get_dma_attr`, which influences AXI/cache behavior fields in `pdata`.
