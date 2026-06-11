# Research: sources/bpf-next/drivers/net/ethernet/8390/Kconfig

Source group: `group-002379-546e4faf0e47`
Grouped report: `Docs/researches/groups/group-002379-546e4faf0e47_research.md`

## `sources/bpf-next/drivers/net/ethernet/8390/Kconfig`
Purpose: configuration menu for the 8390 driver family and individual board drivers.

Important symbols/configuration:
- Top-level gate: `NET_VENDOR_8390`, dependent on `NET_VENDOR_NATSEMI`.
- Driver options: `AX88796`, `AX88796_93CX6`, `XSURF100`, `HYDRA`, `ARM_ETHERH`, `MAC8390`, `MCF8390`, `NE2000`, `NE2K_PCI`, `APNE`, `PCMCIA_PCNET`, `STNIC`, `ZORRO8390`.
- Common selects: many drivers select `CRC32`; AX88796 selects `PHYLIB`, `MDIO_BITBANG`, optionally `EEPROM_93CX6`.

Dependencies:
- Architecture/platform guards drive availability: `ZORRO`, `ARM && ARCH_ACORN`, `COLDFIRE`, `PCMCIA`, `ISA`, `PCI`, etc.

Integration role:
- Encodes which wrappers/board drivers can be built and ensures supporting subsystems are pulled in.

Risks:
- Several old-platform dependencies mean build coverage is fragmented; `COMPILE_TEST` is only present for some entries.
- Shared core can be built in multiple combinations (`8390.o` vs `8390p.o`) depending on driver.

Study notes:
- Useful for mapping which board files consume the generic 8390 core and which optional support libraries they need.
