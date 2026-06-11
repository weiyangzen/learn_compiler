# Research: sources/bpf-next/drivers/net/dsa/microchip/Kconfig

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/Kconfig`
- Purpose: build-time configuration for Microchip KSZ/LAN937x DSA drivers.
- Important symbols/config:
  - `NET_DSA_MICROCHIP_KSZ_COMMON` is the umbrella driver/library option and selects taggers plus helpers (`NET_IEEE8021Q_HELPERS`, `DCB`, `PCS_XPCS`).
  - Transport-specific options: I2C, SPI, and KSZ8863 SMI.
  - Optional `NET_DSA_MICROCHIP_KSZ_PTP` gates timestamp/PTP support for newer families.
- Dependencies/integration:
  - Drives object selection in `microchip/Makefile`.
  - Help text clearly scopes KSZ8 vs KSZ9/LAN937x families.
- Risks:
  - The common option is user-facing and broad; multiple disjoint transports and chip families hang off it.
- Study notes:
  - KSZ8863 SMI is intentionally split from I2C/SPI because its management interface is MDIO-like, not generic SPI/I2C.
