# Research: sources/bpf-next/drivers/irqchip/irqchip.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irqchip.c`
Purpose: common irqchip bootstrap and helper for platform-style irqchip probes. Important symbols are `irqchip_init()` calling `of_irq_init(__irqchip_of_table)` plus `acpi_probe_device_table(irqchip)`, and `platform_irqchip_probe()` which resolves the parent interrupt controller and defers probe if the parent domain is not ready. Dependencies are linker-collected `__irqchip_of_table`, ACPI irqchip device table support, and platform driver match data carrying a `platform_irq_probe_t`. Integration role: this file is the glue that initializes early DT/ACPI irqchips and standardizes deferred probe behavior for platform irqchip drivers. Risks/study notes: `platform_irqchip_probe()` only checks whether any parent domain exists, not whether a specific expected parent subtype is ready.
