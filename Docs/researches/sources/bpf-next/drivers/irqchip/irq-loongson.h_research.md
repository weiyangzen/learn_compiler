# Research: sources/bpf-next/drivers/irqchip/irq-loongson.h

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-loongson.h`
- Purpose: shared declarations for Loongson irqchip ACPI initialization helpers.
- Important symbols: prototypes for `liointc_acpi_init`, `eiointc_acpi_init`, `avecintc_acpi_init`, `htvec_acpi_init`, `pch_lpc_acpi_init`, `pch_pic_acpi_init`, `pch_msi_acpi_init`, `pch_msi_acpi_init_avec`, and `find_pch_pic`.
- Dependencies/integration: all users are Loongson irqchip source files coordinating ACPI MADT parsing and cross-controller bring-up.
- Risks: header shows tight cross-file coupling; the unused/undeclared-in-snippet implementations (`eiointc_acpi_init`, `avecintc_acpi_init`) live elsewhere, so subset understanding is incomplete.
- Study notes: useful map of the Loongson interrupt stack ordering under ACPI.
