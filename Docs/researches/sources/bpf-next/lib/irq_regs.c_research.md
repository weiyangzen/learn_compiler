# Research: sources/bpf-next/lib/irq_regs.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/irq_regs.c`
- Purpose: provide a default per-CPU storage location for saved IRQ register state.
- Important symbols/config: `DEFINE_PER_CPU(struct pt_regs *, __irq_regs)` behind `#ifndef ARCH_HAS_OWN_IRQ_REGS`; exported with `EXPORT_PER_CPU_SYMBOL`.
- Dependencies: percpu infrastructure and arch `irq_regs.h`.
- Integration role: fallback ABI point for code wanting access to current interrupt register frames on architectures that do not define their own storage.
- Risks: only exists when the architecture does not override it.
- Study notes: tiny file, but symbol visibility matters for arch-independent code.
