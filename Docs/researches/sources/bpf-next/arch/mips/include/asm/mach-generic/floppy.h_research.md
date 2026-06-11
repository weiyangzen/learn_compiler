# Research: sources/bpf-next/arch/mips/include/asm/mach-generic/floppy.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-generic/floppy.h`
Purpose: generic PC-style floppy helper layer for MIPS. It provides FDC port access, DMA/IRQ wrappers, buffer allocation, and a default drive-type policy, integrating the floppy driver with generic MIPS DMA and IRQ APIs. Risks/study: there is a duplicated `#define fd_free_irq()` after the inline function, which is harmless but sloppy and worth noting.
