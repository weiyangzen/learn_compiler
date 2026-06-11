# Research: sources/bpf-next/drivers/net/ethernet/via/Kconfig

Source group: `group-002672-f05646bebfab`
Grouped report: `Docs/researches/groups/group-002672-f05646bebfab_research.md`

## `sources/bpf-next/drivers/net/ethernet/via/Kconfig`
- Purpose: Kconfig for VIA Ethernet drivers.
- Important symbols: `VIA_RHINE`, optional `VIA_RHINE_MMIO`, and `VIA_VELOCITY`.
- Dependencies: Rhine depends on PCI or vt8500-style platform support, I/O ports, DMA, and selects `CRC32`/`MII`; Velocity depends on PCI or OF-address/IRQ platform support, DMA, and selects `CRC32`, `CRC_CCITT`, and `MII`.
- Integration role: `VIA_RHINE_MMIO` is a build-time behavioral switch, not a separate driver; it changes whether Rhine prefers MMIO over PIO.
- Risks/study notes: both drivers still carry platform-bus support paths, so portability is broader than typical PCI-only NIC drivers; the Kconfig split implies two substantially different hardware families under one vendor menu.
