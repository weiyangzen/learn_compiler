# Research: sources/bpf-next/arch/powerpc/platforms/85xx/socrates_fpga_pic.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/socrates_fpga_pic.c`
- Purpose/role: custom IRQ controller driver for the Socrates FPGA PIC, layered as an irq_domain plus chained handlers behind MPIC lines.
- Key symbols/deps: `fpga_irqs[]` routing/type table, `socrates_fpga_pic_chip`, `socrates_fpga_pic_host_ops`, `socrates_fpga_pic_cascade()`, register layout `FPGA_PIC_IRQCFG/IRQMASK`.
- Risks/study notes: routing is partly DT-provided via the third interrupt cell and partly constrained by the static table; code assumes level semantics and uses raw spinlocking around shared MMIO state.
