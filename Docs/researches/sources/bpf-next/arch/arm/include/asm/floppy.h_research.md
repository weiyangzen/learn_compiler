# Research: sources/bpf-next/arch/arm/include/asm/floppy.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/floppy.h`
Purpose: ARM floppy controller glue on top of legacy DMA/IRQ APIs. Key symbols include `fd_outb` drive-select remapping, IRQ/DMA request helpers, `fd_dma_setup()`, geometry constants, and the `driveswap` boot-param helper via `EXTRA_FLOPPY_PARAMS`. Depends on floppy core macros, legacy DMA API, and ISA-like I/O. Risks/study: strongly platform-legacy code; `floppy_selects` encoding and drive swap behavior are hardware-specific.
