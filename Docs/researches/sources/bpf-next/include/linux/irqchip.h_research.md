# Research: sources/bpf-next/include/linux/irqchip.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip.h`
Purpose: irqchip-driver registration macros for DT and ACPI plus platform-driver scaffolding. Important symbols: typechecked callback typedefs, `IRQCHIP_DECLARE`, `IRQCHIP_PLATFORM_DRIVER_BEGIN/MATCH/END`, `IRQCHIP_ACPI_DECLARE`, `platform_irqchip_probe()`, and `irqchip_init()`. Dependencies: ACPI, OF, platform devices, and module macros. Risks/study notes: this file is mostly macro plumbing; the typecheck helpers are important because they enforce init/probe callback signatures at compile time.
