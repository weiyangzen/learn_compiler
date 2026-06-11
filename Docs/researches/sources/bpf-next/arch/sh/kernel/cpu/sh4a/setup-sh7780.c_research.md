# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7780.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7780.c`
SH7780 setup registers two SCIFs, two TMUs, RTC, and two DMA engines, with `plat_early_device_setup()` conditionally clearing `SCSCR_CKE1` on `mach_is_sh2007()`. Important configuration is the differing DMA controller resource models: DMAC0 has DMARS, DMAC1 does not, and both expose “error_irq” entries using shared vectors rather than dedicated error vectors. Integration role is standard platform publishing plus interrupt-controller definition with external IRQ/IRL pin-mode switching. Risks are board-specific serial clock behavior, shared DMA IRQ semantics, and the note that the exposed DMA error vectors are not the real hardware error vectors.
