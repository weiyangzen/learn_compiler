# Research: sources/bpf-next/arch/loongarch/include/asm/irq.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/irq.h`
Primary IRQ topology and numbering header. It defines IRQ stack layout helpers, vector-space layout (`NR_VECTORS`, AVEC masks/shifts), ACPI/PCH/MSI grouping, legacy/global IRQ number ranges, and `get_percpu_irq()` via an IRQ domain lookup on `cpuintc_handle`. Integration spans platform interrupt-controller setup and per-CPU IRQ mapping; study the many fixed numbering assumptions before changing controllers.
