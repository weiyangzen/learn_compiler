# Research: sources/bpf-next/arch/powerpc/include/asm/irq.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/irq.h`
- Purpose: top-level PowerPC IRQ declarations and per-CPU IRQ stack pointers.
- Important symbols: `ppc_n_lost_interrupts`, `NR_IRQS`, `NR_IRQS_LEGACY`, `virq_to_hw()`, optional BookE critical/debug/mcheck stacks, generic `hardirq_ctx` / `softirq_ctx`, `__do_IRQ()`, `irq_choose_cpu()`, optional backtrace trigger hook.
- Dependencies/integration: sits above IRQ domains/virqs and below low-level interrupt entry code.
- Risks/study notes: stack arrays are exposed as raw `void *`; correct per-CPU setup is assumed elsewhere.
