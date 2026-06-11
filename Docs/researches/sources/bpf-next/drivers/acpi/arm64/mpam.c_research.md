# Research: sources/bpf-next/drivers/acpi/arm64/mpam.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/arm64/mpam.c`
- Purpose: parses the ACPI MPAM table and registers one platform device per MSC, leaving resource discovery details for the MPAM driver.
- Important symbols/configuration: interrupt flag macros, `_is_ppi_partition()`, `acpi_mpam_register_irq()`, `acpi_mpam_parse_resources()`, `parse_msc_pm_link()`, `acpi_mpam_parse_msc()`, `acpi_mpam_parse()`, `acpi_mpam_count_msc()`.
- Dependencies: ACPI MPAM structures, MPAM core APIs like `mpam_ris_create()`, platform devices, ACPI processor/container discovery, software-node properties.
- Integration role: converts ACPI MSC entries into `"mpam_msc"` platform devices with MMIO or PCC configuration, optional IRQs, `arm,not-ready-us`, and optional `cpu_affinity`, while also exposing a count helper for sizing the MPAM subsystem.
- Risks: reserved fields cause the MSC to be skipped for safe parsing while still counting toward total MSCs, intentionally preventing full driver enablement when firmware looks unfamiliar. Partitioned interrupts are logged as unsupported.
- Study notes: resource parsing is separate from device parsing. The platform device stores a copy of the raw MSC table entry so later code can inspect controlled resources and functional dependencies.
