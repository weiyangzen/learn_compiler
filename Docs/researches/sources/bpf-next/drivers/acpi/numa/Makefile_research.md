# Research: sources/bpf-next/drivers/acpi/numa/Makefile

Source group: `group-001033-764b7855e8f0`
Grouped report: `Docs/researches/groups/group-001033-764b7855e8f0_research.md`

## `sources/bpf-next/drivers/acpi/numa/Makefile`
- Purpose: object wiring for the ACPI NUMA subdirectory.
- Important symbols/config: `srat.o` builds under `CONFIG_ACPI_NUMA`; `hmat.o` builds under `CONFIG_ACPI_HMAT`.
- Dependencies/integration, risks, study notes: no logic here, but it confirms `hmat.c` is an optional layer above the SRAT NUMA core rather than a standalone parser.
