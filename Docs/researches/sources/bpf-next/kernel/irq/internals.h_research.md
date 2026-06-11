# Research: sources/bpf-next/kernel/irq/internals.h

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/internals.h`
Private header for `kernel/irq/`: defines internal state bits (`IRQS_*`, `IRQTF_*`), scoped descriptor-lock helpers, inline `irqd`/descriptor state mutators, pending-move abstractions, PM stubs, debugfs hooks, and prototypes shared across the directory. It is the glue that normalizes feature-dependent behavior under many Kconfig combinations. Study note: many flow-control rules in the C files only make sense after mapping these internal flags and helper macros.
