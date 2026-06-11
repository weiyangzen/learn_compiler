# Research: sources/bpf-next/kernel/irq/cpuhotplug.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/cpuhotplug.c`
IRQ migration and managed-affinity restoration for CPU hotplug: `irq_migrate_all_off_this_cpu()` walks active IRQs and calls `migrate_one_irq()` to reassign started non-percpu interrupts away from the outgoing CPU, including fallback “break affinity” behavior. `irq_affinity_online_cpu()` later restores managed IRQ affinity or restarts managed-shutdown interrupts when CPUs come back. Dependencies include effective affinity masks, pending-move helpers, hotplug/isolation policies, and chip `irq_set_affinity`; key risk is correctness under races with in-flight moves and chips with limited vector availability.
