# Research: sources/bpf-next/arch/x86/kernel/irq_work.c

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/irq_work.c`
- Purpose: x86 APIC-backed delivery for `irq_work`.
- Symbols: `sysvec_irq_work` and `arch_irq_work_raise()`.
- Handler behavior: acknowledges APIC EOI, traces entry/exit, bumps `apic_irq_work_irqs`, and runs `irq_work_run()`.
- Raising path: sends `IRQ_WORK_VECTOR` to self via local APIC if interrupt-based irq_work delivery is available, then waits for ICR idle.
- Integration role: architecture-specific backend used by generic `irq_work` core when local APIC exists.
