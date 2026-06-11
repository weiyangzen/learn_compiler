# Research: sources/bpf-next/arch/powerpc/kernel/irq_64.c

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/irq_64.c`
Purpose: 64-bit soft-mask interrupt state management, replay of deferred interrupts, idle-entry preparation, and Book3S wakeup reason decoding.

Important symbols/configuration: `__replay_soft_interrupts()` synthesizes `pt_regs` and replays HMI/DEC/EE/doorbell/PMI in priority order; `arch_local_irq_restore()` is the central soft-mask restore/replay state machine using PACA restart-safe transitions; `prep_irq_for_idle()` and `prep_irq_for_idle_irqsoff()` sanitize pending state before idle; `irq_set_pending_from_srr1()` maps Book3S idle wake reasons to PACA bits. `CONFIG_PPC_BOOK3S`, `CONFIG_PPC_KUAP`, `CONFIG_PPC_IRQ_SOFT_MASK_DEBUG`, and `CONFIG_PPC_DOORBELL` matter heavily.

Dependencies/integration: relies on PACA fields (`irq_happened`, `irq_soft_mask`, KUAP state), low-level helpers like `__hard_irq_disable/enable`, replay consumers (`do_IRQ`, `timer_interrupt`, `performance_monitor_exception`, etc.), and restart-table-aware assembly return code in `interrupt_64.S`.

Risks: this file encodes the nontrivial invariant that pending soft-masked interrupts must not be lost or overtaken by newly arriving ones; replay can recurse via softirq processing, so preempt/irq_enter/irq_exit ordering is deliberate; KUAP save/restore around replay is a correctness guard for unexpected callers.

Study notes: `arch_local_irq_restore()` is the key routine; understand the distinct cases for simple enable, hard-disabled pending-only, and full replay-required paths.
