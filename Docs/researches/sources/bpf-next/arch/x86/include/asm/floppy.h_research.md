# Research: sources/bpf-next/arch/x86/include/asm/floppy.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/floppy.h`
Provides x86-specific floppy DMA/PIO support, including hardware-vs-virtual DMA selection, I/O helpers with extra delay, IRQ hookup, and CMOS-based drive type queries. It integrates legacy ISA DMA, `vmalloc` fallback, and floppy interrupt flow; risks are global mutable PDMA state, 16MB/64KB DMA constraints, and mixed real/virtual DMA behavior hidden behind `fd_routine[]`.
