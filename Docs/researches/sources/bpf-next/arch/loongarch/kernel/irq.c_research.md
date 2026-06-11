# Research: sources/bpf-next/arch/loongarch/kernel/irq.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/irq.c`
Purpose: IRQ topology/bootstrap, spurious IRQ accounting, ACPI MCFG-derived vector grouping, and per-CPU IRQ stack allocation. Important symbols are `ack_bad_irq`, `spurious_interrupt`, `arch_show_interrupts`, `arch_probe_nr_irqs`, and `init_IRQ`; globals `pch_group` and `msi_group` are filled from ACPI MCFG parsing. Dependencies include ACPI tables, irqchip init, SMP IPI setup, and Loongson platform config (`loongson_sysconf.cores_io_master`, `cpu_has_avecint`). Integration role: establishes interrupt namespace sizing, CPU IRQ stacks, and early vector-parent group metadata before drivers/programmed IRQ use. Risks/study notes: `alloc_pages_node()` results are not visibly checked here; IRQ count computation changes when `cpu_has_avecint` is present.
