# Research: sources/bpf-next/drivers/acpi/arm64/init.h

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/arm64/init.h`
- Purpose: local header declaring ARM64 ACPI init entry points used by `init.c`.
- Important symbols/configuration: prototypes for `acpi_agdi_init()`, `acpi_apmt_init()`, `acpi_iort_init()`, `acpi_amba_init()`.
- Dependencies: only `<linux/init.h>`.
- Integration role: provides the minimal cross-file interface for ARM64 ACPI init sequencing.
- Risks: none in isolation.
- Study notes: absence of GTDT/MPAM declarations matches their self-contained initcall-based registration instead of dispatch through `acpi_arch_init()`.
