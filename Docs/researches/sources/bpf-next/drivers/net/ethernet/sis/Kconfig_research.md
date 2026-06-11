# Research: sources/bpf-next/drivers/net/ethernet/sis/Kconfig

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sis/Kconfig`
- Purpose: Kconfig menu for SiS Ethernet drivers.
- Important symbols/configuration: `NET_VENDOR_SIS` gate; `SIS900` and `SIS190` tristates, both depending on `PCI && HAS_IOPORT` and selecting `CRC32` and `MII`.
- Dependencies: standard PCI/MII/Kconfig plumbing.
- Integration role: controls inclusion of `sis900.o` and `sis190.o`.
- Risks: none from the visible file.
- Study notes: this work item only includes the config/build stubs, not the actual SiS driver implementations.
