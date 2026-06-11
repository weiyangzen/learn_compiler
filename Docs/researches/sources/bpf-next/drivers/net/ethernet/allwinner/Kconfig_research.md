# Research: sources/bpf-next/drivers/net/ethernet/allwinner/Kconfig

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/allwinner/Kconfig`
- Kconfig menu for Allwinner Ethernet devices, currently exposing the `SUN4I_EMAC` platform driver.
- Important symbols/configuration: `NET_VENDOR_ALLWINNER`, `SUN4I_EMAC`, dependencies on `ARCH_SUNXI` and `OF`, and selects for `CRC32`, `MII`, `PHYLIB`, `MDIO_SUN4I`.
- Dependencies: Sunxi architecture and device tree support.
- Integration role: build-time gate for the A10 EMAC driver and its supporting PHY/MDIO stack.
- Risks/study notes: the vendor menu itself depends on `ARCH_SUNXI`, so the driver is not even visible elsewhere.
