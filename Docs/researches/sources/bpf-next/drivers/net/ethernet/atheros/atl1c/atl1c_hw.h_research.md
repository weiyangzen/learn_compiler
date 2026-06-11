# Research: sources/bpf-next/drivers/net/ethernet/atheros/atl1c/atl1c_hw.h

Source group: `group-002396-08b0e7c92da5`
Grouped report: `Docs/researches/groups/group-002396-08b0e7c92da5_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1c/atl1c_hw.h`
Purpose: register map and helper macros for `atl1c` hardware, including PCIe/MAC/DMA/PHY/MDIO definitions and exported low-level function prototypes.
Important symbols/configuration: `FIELD_GETX/SETX/FIELDX`, PCI IDs/revisions, MMIO register offsets, interrupt masks, DMA/RX/TX configuration fields, WoL bits, and MIIDBG/MIIEXT constants. Integration role is foundational: every `atl1c` source file consumes these hardware ABI constants; study it alongside `atl1c_hw.c` to connect register programming with behavior.
