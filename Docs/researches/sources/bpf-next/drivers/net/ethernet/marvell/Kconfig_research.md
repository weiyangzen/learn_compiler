# Research: sources/bpf-next/drivers/net/ethernet/marvell/Kconfig

Source group: `group-002526-6b3da66588ae`
Grouped report: `Docs/researches/groups/group-002526-6b3da66588ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/Kconfig`
- Purpose: Marvell Ethernet vendor Kconfig menu for multiple MAC/MDIO drivers and subdirectories.
- Important symbols/configuration:
  - Vendor gate `NET_VENDOR_MARVELL`, default `y`, with broad architecture/network dependencies.
  - Driver symbols: `MV643XX_ETH`, `MVMDIO`, `MVNETA`, `MVNETA_BM_ENABLE`, internal `MVNETA_BM`, `MVPP2`, `MVPP2_PTP`, `PXA168_ETH`, `SKGE`, `SKY2`, and debug toggles.
  - Includes nested Kconfigs for `octeontx2`, `octeon_ep`, `octeon_ep_vf`, `prestera`.
- Dependencies:
  - Selects `PHYLIB`, `PHYLINK`, `PAGE_POOL`, `HWBM`, `GENERIC_ALLOCATOR`, CRC32, depending on driver.
- Integration role:
  - Central configuration surface for legacy PCI NICs, SoC MACs, MDIO bus support, and Marvell switch/NIC families.
- Risks:
  - Dependency combinations are nontrivial, especially `MVNETA_BM` forcing built-in vs module constraints.
- Study notes:
  - Useful for understanding which Marvell drivers share MDIO/PHY infrastructure and which are legacy vs modern.
