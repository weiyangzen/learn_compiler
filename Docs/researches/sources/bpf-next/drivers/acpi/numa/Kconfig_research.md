# Research: sources/bpf-next/drivers/acpi/numa/Kconfig

Source group: `group-001033-764b7855e8f0`
Grouped report: `Docs/researches/groups/group-001033-764b7855e8f0_research.md`

## `sources/bpf-next/drivers/acpi/numa/Kconfig`
- Purpose: build-time feature gating for ACPI NUMA parsing and HMAT support.
- Important symbols/config: `ACPI_NUMA` is a `def_bool NUMA && !X86`; `ACPI_HMAT` depends on `ACPI_NUMA` and selects `HMEM_REPORTING` and `MEMREGION`.
- Dependencies/integration, risks, study notes: this directly controls whether `srat.c` and `hmat.c` participate in the build; visible implication is that HMAT support exists only when the ACPI NUMA core option is active.
