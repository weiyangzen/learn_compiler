# Research: sources/bpf-next/arch/mips/include/asm/irq_cpu.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/irq_cpu.h`
- Purpose: CPU-local interrupt controller init declarations.
- Important symbols/config: `mips_cpu_irq_init()`, optional OF init hook `mips_cpu_irq_of_init()`.
- Dependencies/integration/risk: simple bridge between platform init and CPU IRQ chip/domain code.
