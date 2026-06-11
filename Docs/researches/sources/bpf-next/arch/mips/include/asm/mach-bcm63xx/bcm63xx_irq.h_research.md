# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_irq.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_irq.h`
Purpose: defines BCM63xx global IRQ numbering bases shared by the CPU header. `IRQ_INTERNAL_BASE`, `IRQ_EXTERNAL_BASE`, and `IRQ_EXT_{0..3}` integrate SoC-local interrupt maps with Linux IRQ numbering. Risks/study: this file is small, but many macros in `bcm63xx_cpu.h` assume these exact base values.
