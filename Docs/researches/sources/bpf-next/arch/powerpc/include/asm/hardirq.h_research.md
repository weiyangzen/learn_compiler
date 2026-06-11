# Research: sources/bpf-next/arch/powerpc/include/asm/hardirq.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/hardirq.h`
- Purpose: per-CPU IRQ accounting declarations for PowerPC.
- Important symbols: `irq_cpustat_t` fields for softirq pending and platform-specific interrupt counters, `DECLARE_PER_CPU_SHARED_ALIGNED(irq_stat)`, `ack_bad_irq()`, `arch_irq_stat_cpu()`.
- Dependencies/integration: plugs into generic hardirq accounting via `__ARCH_IRQ_STAT` and `__ARCH_IRQ_EXIT_IRQS_DISABLED`.
- Risks/study notes: counter composition is config-dependent (`PPC_WATCHDOG`, `PPC_DOORBELL`), so readers must not assume stable layout across builds.
