# Research: sources/bpf-next/arch/arm64/kernel/irq.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/irq.c`
Purpose: initialize arm64 IRQ/FIQ root handling, per-CPU IRQ stacks, optional shadow call stacks, and softirq-on-own-stack support. Important symbols are per-CPU `irq_stack_ptr`, `irq_shadow_call_stack_ptr`, `handle_arch_irq` / `handle_arch_fiq`, `set_handle_irq()/set_handle_fiq()`, and `init_IRQ()`. Dependencies include `irqchip_init()`, vmap stack allocation, SCS allocation, and priority masking support via `system_uses_irq_prio_masking()`. Integration role: this is the architecture entry-side plumbing that gives interrupt code a dedicated execution context before chip-specific dispatch runs. Risks are mostly early init failures leaving default panic handlers in place, and stack/SCS allocation correctness per CPU. Study notes: root handler registration is one-shot and intentionally immutable after init.
