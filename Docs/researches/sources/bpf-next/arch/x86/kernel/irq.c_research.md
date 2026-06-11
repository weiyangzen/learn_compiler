# Research: sources/bpf-next/arch/x86/kernel/irq.c

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/irq.c`
- Purpose: common x86 IRQ dispatch and statistics code shared by 32-bit and 64-bit, plus APIC/KVM/platform sysvec handlers.
- Important state: per-CPU `irq_stat`, `__softirq_pending`, `hardirq_stack_ptr`, global `irq_err_count`, and per-CPU `vector_irq[]` mapping consumed by dispatch.
- Main dispatch: `common_interrupt` calls `call_irq_handler()`, which looks up `vector_irq[vector]`, reevaluates under `vector_lock` for races with vector setup/teardown, and either handles the IRQ or issues `apic_eoi()` for unused/shutdown vectors.
- Visibility/integration: `arch_show_interrupts()` and `arch_irq_stat_cpu()` export architecture-specific counters to `/proc/interrupts` and `/proc/stat`; many counters are conditional on APIC, SMP, MCE, KVM, Hyper-V, etc.
- Sysvec coverage: includes handlers for platform IPIs, guest-mediated PMIs, KVM posted interrupts/wakeup/nested wakeups, posted MSI notifications, and thermal interrupts.
- Hotplug path: `fixup_irqs()` migrates/retriggers vectors off an offline CPU after a short delay, handling pending IRR state and marking unused vectors.
- Risks/study notes: vector/desc races are explicitly handled; posted MSI notification logic coalesces PIR harvesting to reduce overhead but depends on precise APIC/PI state transitions.
