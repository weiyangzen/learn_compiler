# Research: sources/bpf-next/arch/sparc/include/asm/floppy_32.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/floppy_32.h`
Purpose: SPARC32 adaptation layer for generic floppy driver, including controller access, pseudo-DMA, PROM probing, and IRQ hookup. Important symbols: `struct sun_flpy_controller`, `sun_fdops`, `sun_floppy_init()`, `sun_82072/82077_*` port helpers, `doing_pdma`, `sun_fd_*` DMA stubs, `sparc_eject()`. Dependencies: OF/PROM APIs, auxio, IRQ, page/setup headers, generic floppy globals like `FLOPPY_IRQ`, `allowed_drive_mask`, `floppy_interrupt`. Integration role: translates generic floppy operations into sun4m-specific MMIO/pseudo-DMA behavior. Risks/study notes: pervasive global state, pseudo-DMA dependence, and direct PROM probing make this fragile; several paths `panic()` on unexpected register access.
