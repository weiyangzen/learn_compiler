# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/Makefile

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/Makefile`
- Purpose: Kbuild recipe for the Atlantic driver object graph.
- Important symbols: `atlantic-objs` lists the core driver, hardware generations (`hw_atl/*`, `hw_atl2/*`), filtering, PHY, drvinfo, ethtool, and MACsec support; conditional additions are `aq_macsec.o` for `CONFIG_MACSEC` and `aq_ptp.o` for `CONFIG_PTP_1588_CLOCK`.
- Integration role: this file defines the driver’s compilation unit boundaries and feature-conditional object composition.
- Study notes: the visible files here are only part of the module; most hardware-specific logic lives in the listed `hw_atl*` objects.
