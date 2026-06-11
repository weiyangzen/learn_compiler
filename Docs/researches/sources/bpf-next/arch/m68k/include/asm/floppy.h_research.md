# Research: sources/bpf-next/arch/m68k/include/asm/floppy.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/floppy.h`
Purpose: m68k glue for the generic floppy driver, mainly Q40 and Sun3x, including pseudo-DMA setup and the interrupt entrypoint `floppy_hardint()`. Important symbols are platform-selected I/O helpers (`fd_inb`, `fd_outb`), IRQ/DMA shims (`fd_request_irq`, `fd_request_dma`, `fd_dma_setup`), `m68k_floppy_init()`, and the virtual-DMA globals (`virtual_dma_*`, `doing_pdma`). Dependencies include `<asm/io.h>`, `<linux/vmalloc.h>`, `<asm/sun3xflop.h>`, `dma_spin_lock`, platform macros like `MACH_IS_Q40`, and generic floppy symbols such as `floppy_interrupt`, `FD_STATUS`, `FD_DATA`, `STATUS_DMA`, and `use_virtual_dma`. Integration role is as an arch header consumed by common floppy code via expected macro names; risks/study notes: heavy global mutable state, config/platform branching in inline code, and tight coupling to register semantics make IRQ/PDMA bugs likely and hard to test.
