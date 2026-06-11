# Research: sources/bpf-next/arch/alpha/include/asm/floppy.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/floppy.h`
Purpose: Alpha-specific floppy driver hooks, mostly ISA DMA/IRQ wrappers with optional PCI DMA mapping. Key symbols: `fd_*` macros, `alpha_fd_dma_setup()`, `FDC1/FDC2`, `FLOPPY0_TYPE`. Depends on DMA APIs, `isa_bridge`, and legacy IRQ/DMA helpers; role is adapting generic floppy code to Alpha bus/DMA quirks. Risks/study: `alpha_fd_dma_setup()` caches the previous DMA mapping and reuses/unmaps it based on `(addr,size,dir)` identity.
