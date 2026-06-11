# Research: sources/bpf-next/arch/powerpc/platforms/86xx/pic.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/86xx/pic.c`
- Purpose/role: shared 86xx IRQ init around MPIC, optionally cascading an i8259.
- Key symbols/deps: `mpc86xx_init_irq()`, `mpc86xx_8259_cascade()`, DT `"chrp,iic"`, `mpic_alloc()/mpic_init()`, `i8259_init()`.
- Risks/study notes: common PIC init is a central integration point for 86xx boards; i8259 absence is tolerated, implying some boards run MPIC-only.
