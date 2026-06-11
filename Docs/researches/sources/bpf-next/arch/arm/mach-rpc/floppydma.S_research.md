# Research: sources/bpf-next/arch/arm/mach-rpc/floppydma.S

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rpc/floppydma.S`
FIQ handlers for floppy DMA in/out, manipulating `r9/r10/r11` as residue/buffer/device pointers. These routines are tightly coupled to `dma.c`’s `set_fiq_regs()` setup and are performance-sensitive hand-coded I/O loops.
