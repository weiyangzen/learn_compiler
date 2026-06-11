# Research: sources/bpf-next/drivers/acpi/irq.c

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/irq.c`
- Purpose: ACPI GSI/IRQ translation layer, converting ACPI interrupt descriptions into Linux IRQ mappings and fwspecs.
- Important symbols/config: global IRQ model `acpi_irq_model`; dispatcher hooks `acpi_set_irq_model`, `acpi_get_gsi_dispatcher`, `acpi_set_gsi_to_irq_fallback`; mapping APIs `acpi_gsi_to_irq`, `acpi_register_gsi`, `acpi_unregister_gsi`, `acpi_irq_get`, `acpi_irq_get_affinity`, `acpi_irq_create_hierarchy`.
- Dependencies: irqdomain core, ACPI resource parsing, firmware node handles, optional OF-independent domain lookup.
- Integration role: foundational interrupt translation used by ACPI-aware drivers and platform code to resolve `_CRS` IRQ resources or bare GSIs into Linux IRQ numbers.
- Risks: behavior depends on architecture installing a GSI dispatcher; otherwise mappings fail or defer. `_CRS` parsing skips producer extended IRQs and relies on firmware node resolution from resource sources, so bad AML descriptions surface as lookup failure.
- Study notes: the key parser is `acpi_irq_parse_one()`, which flattens multiple IRQ/extended-IRQ resources into a single indexed view.
