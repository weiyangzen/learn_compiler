# Research: sources/bpf-next/arch/powerpc/platforms/8xx/pic.h

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/8xx/pic.h`
- Purpose/role: local declarations for the 8xx PIC plus a helper for level-mask encoding.
- Key symbols/deps: `mpc8xx_pic_init()`, `mpc8xx_get_irq()`, `mk_int_int_mask()`.
- Risks/study notes: tiny, but the helper documents that some internal interrupt registers use bitmasks rather than IRQ numbers.
