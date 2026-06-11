# Research: sources/bpf-next/include/linux/bcma/bcma_driver_pci.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bcma/bcma_driver_pci.h`
- Purpose: register definitions and driver state for the original BCMA PCI/PCIe core.
- Important symbols: PCI core register space (`BCMA_CORE_PCI_*`), MDIO/SerDes access bitfields, config-space access macros, hostmode support structs (`bcma_drv_pci_host`), `struct bcma_drv_pci`, power-save hooks, and optional hostmode PCI BIOS/platform helpers.
- Dependencies: PCI types, BCMA bus/core infrastructure, optional hostmode config.
- Integration role: supports both device/client-side and hostmode operation of BCMA PCI/PCIe cores, including config-space access, mailbox interrupts, GPIO, SerDes programming, and SPROM shadow handling.
- Risks: the header mixes legacy PCI and PCIe-specific registers and rev-dependent MDIO encodings. Hostmode support is strongly config-gated. There is a suspicious trailing incomplete macro line `#define BCMA_CORE_PCI_` in the provided text, which would matter if this exact source is compiled as shown.
- Study notes: separate three layers when studying users: backplane↔PCI translation windows, PCIe internal/MDIO diagnostics, and optional host-controller plumbing.
