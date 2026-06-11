# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/system_local.c

Source group: `group-003332-3c7be102bf8b`
Grouped report: `Docs/researches/groups/group-003332-3c7be102bf8b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/system_local.c`
Purpose: concrete address-map definition file for the IDs declared in `system_global.h`. It initializes `*_BASE` arrays for ISP, SP, MMU, DMA, IRQ, GDC, input system, CSI FE/BE, pixelgen, Stream2MMIO, and related blocks.

Integration role: platform-specific hardware binding layer used by register/MMIO helpers. Risks/study notes: these literal addresses are effectively silicon ABI; there is no runtime indirection or validation.
