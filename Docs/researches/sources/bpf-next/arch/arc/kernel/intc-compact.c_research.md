# Research: sources/bpf-next/arch/arc/kernel/intc-compact.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/intc-compact.c`
This is the ARCompact/ARC700 in-core interrupt controller implementation. `arc_init_IRQ()` sets level-2 mask policy and disables all incoming lines early; irqchip ops manipulate `AUX_IENABLE`, and the IRQ domain maps timer IRQ as per-CPU while others use level handlers. Under `CONFIG_ARC_COMPACT_IRQ_LEVELS` it also overrides `arch_local_irq_enable()` to preserve interrupt-level semantics inside ISRs. Risk: priority inversion and nested L1/L2 behavior are hardware-specific and easy to mishandle.
