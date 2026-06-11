# Research: sources/bpf-next/arch/mips/include/asm/irq_regs.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/irq_regs.h`
- Purpose: MIPS implementation of current IRQ `pt_regs` accessors.
- Important symbols/config: `ARCH_HAS_OWN_IRQ_REGS`, `get_irq_regs()`, `set_irq_regs()`.
- Dependencies/integration/risk: stored in `current_thread_info()->regs`; integration point for tracing and generic exception helpers.
