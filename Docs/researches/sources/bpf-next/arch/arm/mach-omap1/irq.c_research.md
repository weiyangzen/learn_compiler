# Research: sources/bpf-next/arch/arm/mach-omap1/irq.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/irq.c`
Purpose: implements OMAP1 interrupt controller setup and top-level IRQ dispatch across variant-specific interrupt banks. Important symbols: `struct omap_irq_bank`, bank tables for 1510/310/1610, `omap1_handle_irq()`, `omap1_init_irq()`, `omap_irq_set_cfg()`, generic-chip allocation in `omap_alloc_gc()`. Dependencies/integration: depends on CPU detection, hardcoded controller register layouts from `hardware.h`, Linux `irq_domain`/generic IRQ chip infrastructure, and installs itself via `set_handle_irq()`. Risks/study notes: assumes bank 0/1 existence in several places (`omap_ack_irq()`, pending-clear path), so correctness depends on selected bank tables; uses legacy IRQ number allocation plus an offset computation for L2 cascade handling that is subtle and worth tracing alongside `NR_IRQS_LEGACY`.
