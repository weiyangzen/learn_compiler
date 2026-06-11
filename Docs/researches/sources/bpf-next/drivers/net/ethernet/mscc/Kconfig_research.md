# Research: sources/bpf-next/drivers/net/ethernet/mscc/Kconfig

Source group: `group-002598-6d4dbd93ebce`
Grouped report: `Docs/researches/groups/group-002598-6d4dbd93ebce_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/Kconfig`
- Purpose: Kconfig menu for Microsemi/Microchip Ethernet switch support, especially the Ocelot switch library and driver.
- Important symbols/configuration: `NET_VENDOR_MICROSEMI` gates the menu; `MSCC_OCELOT_SWITCH_LIB` builds the reusable support library and selects `NET_DEVLINK`, `REGMAP_MMIO`, `PACKING`, `PHYLINK`; `MSCC_OCELOT_SWITCH` builds the actual Ocelot switch driver and selects the library plus `GENERIC_PHY`.
- Dependencies: library depends on `PTP_1588_CLOCK_OPTIONAL`; full driver additionally depends on `BRIDGE`, `NET_SWITCHDEV`, `HAS_IOMEM`, and `OF`.
- Integration role: explicitly separates reusable switch core/library code from the deployable switchdev driver.
- Risks: configuration split matters; code in `ocelot.c` is library-grade and may be reused by DSA or switchdev consumers, not only the standalone driver.
- Study notes: the library/driver split explains the Makefile composition and why `ocelot.c` exports many symbols.
