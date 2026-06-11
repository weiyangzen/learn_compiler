# Research: sources/bpf-next/include/linux/hardirq.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/hardirq.h`
- Purpose: core hardirq/NMI context entry/exit API and accounting macros.
- Important symbols/config: `synchronize_irq()`, `synchronize_hardirq()`, `irq_enter()/irq_exit()` and RCU variants; low-level macros `__irq_enter/__irq_exit`, raw variants, `nmi_enter()/nmi_exit()`, `arch_nmi_enter/exit` hooks, and `rcu_irq_enter_check_tick()`.
- Dependencies/integration: ties together preempt count, lockdep, ftrace, context tracking, vtime, and arch-specific hardirq support.
- Risks: these macros manipulate execution-context invariants directly; ordering around lockdep, tracing, and preempt counts is critical, especially for NMI paths.
- Study notes: comments explain why NMI entry points must be `notrace` and why hardirq context accounting can use non-atomic ops.
