# Research: sources/bpf-next/arch/sh/boards/mach-se/7722/irq.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-se/7722/irq.c`
Purpose: FPGA IRQ-domain setup for SE7722 with two chained parent IRQs. Important symbols: remapped `se7722_irq_regs`, linear `se7722_irq_domain`, generic-chip creation on `IRQ01_MASK_REG`, and chained demux on CPU `IRQ0` and `IRQ1`. Dependencies/integration: `setup.c` uses `irq_find_mapping()` on the exported domain to fill Ethernet and MRSHPC resource IRQs. Risks/study: like SE7343, device setup depends on the domain being ready before `device_initcall` consumers run.
