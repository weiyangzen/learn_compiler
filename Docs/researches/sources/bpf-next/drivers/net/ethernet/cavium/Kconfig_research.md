# Research: sources/bpf-next/drivers/net/ethernet/cavium/Kconfig

Source group: `group-002423-1d8a899681d0`
Grouped report: `Docs/researches/groups/group-002423-1d8a899681d0_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/Kconfig`
- Purpose: Kconfig menu for Cavium Ethernet drivers and shared support blocks.
- Important symbols: top-level vendor gate `NET_VENDOR_CAVIUM`; functional drivers `THUNDER_NIC_PF/VF/BGX/RGX`, `LIQUIDIO`, `LIQUIDIO_VF`, `OCTEON_MGMT_ETHERNET`; shared service `CAVIUM_PTP`; internal aggregation symbol `LIQUIDIO_CORE`.
- Dependencies/configuration: mostly `64BIT && PCI`; `THUNDER_NIC_*` select PHY/MDIO pieces; `LIQUIDIO` selects `CRC32`, `FW_LOADER`, `NET_DEVLINK`, and `LIQUIDIO_CORE`; `CAVIUM_PTP` depends on `PTP_1588_CLOCK`.
- Integration role: defines build-time feature graph and shared selections so hardware-specific drivers can rely on common blocks such as PTP or LiquidIO core objects.
- Risks: `LIQUIDIO` redundantly lists `depends on 64BIT && PCI` and `depends on PCI`; `THUNDER_NIC_VF` only `imply`s `CAVIUM_PTP`, so timestamp support may be absent at runtime even if consumers expect it.
- Study notes: read with the Makefiles to see which directories/objects are gated by each symbol.
