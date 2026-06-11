# Research: sources/bpf-next/arch/sparc/kernel/leon_kernel.c

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/leon_kernel.c`
Purpose: core LEON platform IRQ and timer initialization for sparc32, including IRQ controller setup, GPTIMER clocksource/clockevent wiring, and optional extended IRQ controller support. Important symbols are global register bases `leon3_irqctrl_regs`/`leon3_gptimer_regs`, IRQ chip ops in `leon_irq`, `leon_init_timers()`, `leon_build_device_irq()`, `leon_update_virq_handling()`, and `leon_init_IRQ()`. Dependencies include device tree properties under `/ambapp0`, LEON bypass load/store macros, generic IRQ core, and `sparc_config` function pointers. Integration role: foundational platform bring-up for interrupts and periodic timer delivery, including SMP per-CPU timer IRQ behavior when enabled. Risks/study notes: code assumes specific DT node names/fallback aliases, mutates trap-table-related behavior on SMP, and contains empty stubs for profile IRQ loading/clearing that matter for feature completeness.
