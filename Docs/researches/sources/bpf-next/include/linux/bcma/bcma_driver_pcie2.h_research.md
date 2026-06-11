# Research: sources/bpf-next/include/linux/bcma/bcma_driver_pcie2.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bcma/bcma_driver_pcie2.h`
- Purpose: register definitions and lightweight state for the BCMA PCIe Gen2 core.
- Important symbols: `BCMA_CORE_PCIE2_*` register map for clock/reset, PM, LTR, interrupts, MSI/EQ windows, inbound/outbound address mapping, SPROM shadow, memory/ECC, and misc status; `struct bcma_drv_pcie2` stores core pointer and negotiated/request size; read/write/set/mask helpers.
- Dependencies: BCMA accessors via included context.
- Integration role: used by Broadcom Gen2 PCIe core support for link/power management, host/device interrupt mapping, MSI routing, and config-space indirect access.
- Risks: dense low-level register surface with many host/device dual-use registers. LTR and mapping registers imply firmware/hardware coordination requirements not visible here.
- Study notes: `reqsize` suggests negotiated PCIe request-size tracking; the register map is broader and more modern than `bcma_driver_pci.h`, especially around MSI and event queues.
