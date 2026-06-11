# Research: sources/bpf-next/drivers/phy/st/phy-spear1340-miphy.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/st/phy-spear1340-miphy.c`
- Purpose: SPEAr1340 SATA/PCIe MiPHY switch driver with explicit SATA power-domain handling.
- Important symbols: `spear1340_miphy_sata_init/exit()` program misc regs, power SATA domain, and deassert/assert SATA reset with fixed sleeps; PCIe path only updates config regs. PM sleep hooks re-run SATA exit/init.
- Dependencies/config: requires `misc` syscon phandle; phandle args select SATA vs PCIe mode.
- Integration role: protocol mux/config block between consumers and shared MiPHY hardware.
- Risks/study notes: same shared-mode caveat as SPEAr1310: `priv->mode` is a single mutable field. Sleep management only special-cases SATA. Delays are fixed `msleep(20)` windows rather than status polling.
