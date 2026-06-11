# Research: sources/bpf-next/arch/parisc/include/asm/floppy.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/floppy.h`
Architecture-specific floppy support with virtual-DMA fallback, pseudo-DMA interrupt pumping, MMIO register accessors, DMA-buffer allocation, and mode selection between real DMA and PIO-like emulation. It integrates into the generic floppy driver; risks are old global-state design, IRQ-context byte pumping, and low-address/64KB DMA constraints.
