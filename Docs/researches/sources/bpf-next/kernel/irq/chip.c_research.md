# Research: sources/bpf-next/kernel/irq/chip.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/chip.c`
Central IRQ chip and flow-handler implementation: sets chips/data/handlers, manages startup/shutdown/enable/disable/mask/unmask state, provides standard handlers (`handle_level_irq`, `handle_edge_irq`, `handle_fasteoi_irq`, `handle_simple_irq`, percpu/NMI variants), and bridges hierarchical parent-chip callbacks. Important symbols include `chained_action`, managed-startup logic, PM/in-progress gating, resend handling, and many exported `irq_chip_*_parent()` helpers. Integration is broad across irqdesc, irqdomain, PM, affinity, MSI, CPU hotplug, and device drivers; risks are state-machine complexity and heavy dependence on accurate `irqd`/`istate` bits and chip callback semantics.
