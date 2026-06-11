# Research: sources/bpf-next/arch/powerpc/platforms/8xx/pic.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/8xx/pic.c`
- Purpose/role: primary 8xx SIU interrupt controller implementation.
- Key symbols/deps: globals `mpc8xx_pic_host`, `mpc8xx_cached_irq_mask`, `siu_reg`; handlers `mpc8xx_mask_irq/unmask_irq/ack/end_irq`, `mpc8xx_set_irq_type()`, `mpc8xx_pic_init()`, `mpc8xx_get_irq()`.
- Risks/study notes: only some external IRQ senses are programmable; code maps DT interrupt specifiers into SIU semantics and manually caches the mask register.
