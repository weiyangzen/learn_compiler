# Research: sources/bpf-next/kernel/irq/irq_sim.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/irq_sim.c`
Interrupt simulator domain for testing and emulation: creates a linear irq_domain backed by software state, with `irq_sim_irqchip` supporting mask/unmask, trigger type, pending-state get/set, and optional request/release resource callbacks supplied in `irq_sim_ops`. Pending interrupts are tracked in a bitmap and delivered asynchronously via `irq_work` to `handle_simple_irq()`. Integration role is test/support infrastructure for fake IRQ producers; risks are limited to simulator semantics, especially that only edge triggers are accepted and pending delivery depends on enable state plus irq_work scheduling.
