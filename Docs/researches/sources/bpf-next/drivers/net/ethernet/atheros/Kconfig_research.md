# Research: sources/bpf-next/drivers/net/ethernet/atheros/Kconfig

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/Kconfig`
- Purpose: Kconfig menu for Atheros/Attansic/Qualcomm Atheros Ethernet drivers in this tree slice.
- Important symbols: `NET_VENDOR_ATHEROS`, `AG71XX`, `ATL1/ATL2/ATL1E/ATL1C`, and `ALX`.
- Dependencies: vendor menu depends on `PCI || ATH79 || COMPILE_TEST`; individual drivers select `PHYLINK`, `MII`, `MDIO`, or `CRC32` as needed.
- Integration role: gates which subdrivers are built and encodes basic feature dependencies.
- Study notes: `AG71XX` implies `NET_SELFTESTS`, which matches the visible ethtool self-test hooks in `ag71xx.c`.
