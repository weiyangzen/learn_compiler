# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7785.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7785.c`
SH7785 setup expands the SH7780 pattern to six SCIFs, two TMUs, dual DMA engines, interrupt-controller tables, and URAM node registration in `plat_mem_setup()`. Important pieces are the two DMA resource blocks, extensive vector/prio tables, and the dual-bank IRQ/IRL mode support (`IRQ_MODE_IRQ7654`, `IRQ_MODE_IRQ3210`, etc.). Dependencies remain the SH DMA engine, platform bus, and INTC core. Main risk is again table fidelity; there is also a mixed model where GPIO/FLCTL/PCI and serial priorities are tightly packed into flat registers.
