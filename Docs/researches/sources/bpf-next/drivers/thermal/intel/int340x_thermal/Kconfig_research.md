# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/Kconfig

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/Kconfig`
- Purpose: Kconfig for the ACPI INT340x participant ecosystem and related helpers.
- Key symbols/config: `INT340X_THERMAL` main option, `INT3406_THERMAL` display participant, hidden `PROC_THERMAL_MMIO_RAPL`, hidden `ACPI_THERMAL_REL`.
- Dependencies/integration: `INT340X_THERMAL` selects thermal netlink, ACPI relationship parsing, ACPI fan/lib support, Intel TCC, platform profile, and optionally MMIO RAPL.
- Risks/study notes: enabling INT340x has broad side effects via `select`; `INT3406_THERMAL` additionally depends on `ACPI_VIDEO`.
