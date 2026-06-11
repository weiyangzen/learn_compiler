# Research: sources/bpf-next/include/linux/bcma/bcma.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bcma/bcma.h`
- Purpose: primary public header for the Broadcom AMBA (BCMA) bus subsystem.
- Important symbols: bus/core identity enums and IDs, `struct bcma_device`, `struct bcma_bus`, `struct bcma_driver`, `struct bcma_host_ops`, driver registration macros, inline MMIO accessors, helper bitmask setters, DMA translation constants, and host-PCI hooks.
- Dependencies: PCI core, mod_devicetable, BCMA sub-driver headers, SSB SPROM sharing, BCMA register definitions.
- Integration role: this is the central object model for discovering BCMA cores, binding per-core drivers, accessing registers, and exposing chip/board/SPROM metadata to child drivers.
- Risks: this is heavily configuration-sensitive. Many fields and helpers only make sense for specific host types or optional features (`CONFIG_BCMA_BLOCKIO`, PCI host support). `bcma_mask32`/`set32` style helpers are read-modify-write and assume safe register semantics.
- Study notes: start from `struct bcma_bus`: it aggregates all core drivers (`drv_cc`, `drv_pci`, `drv_pcie2`, `drv_mips`, `drv_gmac_cmn`) and shows BCMA’s “one bus object, many logical cores” architecture.
