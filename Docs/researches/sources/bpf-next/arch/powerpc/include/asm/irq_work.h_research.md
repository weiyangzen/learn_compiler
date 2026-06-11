# Research: sources/bpf-next/arch/powerpc/include/asm/irq_work.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/irq_work.h`
- Purpose: PowerPC arch hook for irq_work capabilities.
- Important symbols: `arch_irq_work_has_interrupt()` always returns `true`.
- Dependencies/integration: plugs into generic irq_work infrastructure.
- Risks/study notes: no config branching here; architecture declares interrupt-driven irq_work support unconditionally.
