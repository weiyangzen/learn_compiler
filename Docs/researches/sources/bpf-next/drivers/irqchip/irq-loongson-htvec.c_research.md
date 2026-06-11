# Research: sources/bpf-next/drivers/irqchip/irq-loongson-htvec.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-loongson-htvec.c`
- Purpose: IRQ domain + chained dispatcher for Loongson HyperTransport interrupt vectors, supporting up to 8 parent lines and 32 vectors per register.
- Important symbols: `struct htvec`, `htvec_irq_dispatch()`, `htvec_ack_irq()/mask/unmask`, `htvec_domain_alloc/free`, `htvec_init()`, OF and ACPI init paths. `saved_vec_en[]` preserves enable registers over suspend.
- Dependencies/integration: depends on `irq-loongson.h` ACPI helpers (`pch_pic_acpi_init`, `pch_msi_acpi_init`), uses linear irq domain and edge handlers, registers chained handlers for each parent cascade line.
- Risks: global `htvec_priv` is assumed for suspend/ACPI cascade parsing; `htvec_suspend()` only saves enable state, not pending causes; OF init does not reject `num_parents == 0` explicitly before `htvec_init()`.
- Study notes: this is the fan-out stage above PCH PIC/MSI under ACPI; vector number is `bit + 32 * parent_index`, so parent lines partition the hwirq space into banks.
