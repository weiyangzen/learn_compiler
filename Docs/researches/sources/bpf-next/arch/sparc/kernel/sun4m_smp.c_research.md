# Research: sources/bpf-next/arch/sparc/kernel/sun4m_smp.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/sun4m_smp.c`
- Purpose: sun4m SMP backend for CPU bring-up, software-IPI delivery, cross-calls, and per-CPU timer interrupts.
- Important symbols: IPI levels `IRQ_IPI_SINGLE/MASK/RESCHED/CROSS_CALL`, `smp4m_boot_cpus()`, `smp4m_boot_one_cpu()`, `sun4m_cross_call()`, `smp4m_cross_call_irq()`, `smp4m_percpu_timer_interrupt()`, `sun4m_init_smp()`.
- Dependencies: `sun4m_irq_percpu[]` from IRQ backend, common `sparc32_ipi_ops`, PROM `prom_startcpu()`, shared `current_set[]`, and per-CPU clockevent instances.
- Integration role: plugs sun4m-specific IPI transport into the generic 32-bit SMP layer and uses level-14 per-CPU timers for clockevent delivery in SMP mode.
- Risks/study: cross-call state is a single global buffer protected by `cross_call_lock`; AP startup adjusts trampoline entry per CPU by offsetting `sun4m_cpu_startup`.
