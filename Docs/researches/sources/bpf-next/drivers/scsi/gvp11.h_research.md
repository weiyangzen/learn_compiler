# Research: sources/bpf-next/drivers/scsi/gvp11.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/gvp11.h`
Purpose: low-level register map and constants for the GVP Series II DMA/SCSI glue. Important symbols: queue defaults, `GVP11_XFER_MASK`, `struct gvp11_scsiregs`, and `CNTR` bit definitions (`GVP11_DMAC_BUSY`, `...INT_PENDING`, `...DIR_WRITE`). Dependencies/integration: used directly by `gvp11.c` DMA and probe logic. Risks/study notes: this header is hardware-register ABI; note the include guard style is unusual (`#ifndef GVP11_H` without immediate `#define` in the visible snippet), which is worth checking in the real tree for completeness.
