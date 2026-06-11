# Research: sources/bpf-next/arch/powerpc/include/asm/irqflags.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/irqflags.h`
- Purpose: thin include wrapper exposing PowerPC IRQ flag operations through `hw_irq.h`.
- Important symbols: none beyond inclusion of `asm/hw_irq.h`.
- Dependencies/integration: generic Linux IRQ flag code includes this to get `arch_local_irq_*` and related helpers.
- Risks/study notes: behavior is entirely delegated to `hw_irq.h`.
