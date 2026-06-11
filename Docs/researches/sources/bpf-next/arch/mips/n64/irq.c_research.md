# Research: sources/bpf-next/arch/mips/n64/irq.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/n64/irq.c`
- Purpose: Nintendo 64 IRQ bootstrap.
- Important symbols/config: `arch_init_irq()` simply calls `mips_cpu_irq_init()`.
- Dependencies/integration: relies entirely on generic CPU IRQ support.
- Risks/study notes: minimal shim; board-specific interrupt distribution is not implemented here.
