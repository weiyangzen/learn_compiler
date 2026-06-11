# Research: sources/bpf-next/arch/m68k/include/asm/irq.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/irq.h`
Purpose: core m68k IRQ numbering and interrupt-controller declarations. Important symbols are config-dependent `NR_IRQS`, auto-vector constants `IRQ_AUTO_1..7`, `IRQ_USER`, `do_IRQ`, `irq_err_count`, and setup hooks like `m68k_setup_auto_interrupt()` and `m68k_setup_irq_controller()`. Integration role is the arch IRQ contract consumed by platform interrupt code and generic IRQ core. Risks/study notes: `NR_IRQS` varies widely by platform, so mismatched config assumptions can corrupt IRQ tables or routing.
