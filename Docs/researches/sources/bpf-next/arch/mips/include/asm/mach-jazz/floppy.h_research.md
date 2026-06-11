# Research: sources/bpf-next/arch/mips/include/asm/mach-jazz/floppy.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-jazz/floppy.h`
Purpose: Jazz-specific floppy access layer using memory-mapped FDC and Jazz DMA (`vdma_*`). It wraps register accesses, DMA programming, IRQ request/free, and bounce-buffer allocation, integrating the floppy driver with Jazz hardware. Risks/study: `fd_request_dma()` always returns `0`, so resource arbitration is assumed external/nonexistent.
