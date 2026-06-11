# Research: sources/bpf-next/arch/mips/include/asm/mach-rc32434/pci.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/pci.h`
Purpose: large RC32434 PCI host/target controller register, bitfield, DMA, and built-in device configuration header. It defines `struct pci_reg`, `struct pci_msu`, config-space field encodings, local base window controls, DMA transaction types, and a full set of `KORINA_*` constants for initializing the integrated controller; dependencies are basic integer types and endianness via `__MIPSEB__`. Integration is host-bridge setup, config-space access, inbound/outbound window programming, and PCI DMA descriptor semantics; visible risks include dense magic constants, endian-conditional macros, and an apparent typo `#define PCI_CTL PCIM_PRIO 4` that looks malformed and worth verifying before reuse.
