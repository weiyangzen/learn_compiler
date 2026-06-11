# Research: sources/bpf-next/arch/powerpc/kernel/dbell.c

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/dbell.c`
- Purpose: interrupt handler for PowerPC doorbell IPIs.
- Important symbols: `doorbell_exception` under `CONFIG_SMP` and non-SMP stub behavior.
- Dependencies: interrupt tracing, `set_irq_regs()`, `ppc_msgsync()`, hardirq enable helpers, KVM host IPI clearing, per-CPU `irq_stat`, and `smp_ipi_demux_relaxed()`.
- Integration role: receives asynchronous doorbell interrupts, establishes IRQ context, clears host-side pending state, accounts the interrupt, and dispatches the IPI payload.
- Risks/study notes: barrier ordering matters; handler explicitly notes `smp_ipi_demux_relaxed()` can skip an extra barrier because `ppc_msgsync()` already happened.
