# Research: sources/bpf-next/include/acpi/reboot.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/reboot.h`
- Purpose: optional ACPI reboot entry point.
- Important symbols: `acpi_reboot()`.
- Dependencies/integration: enabled only under `CONFIG_ACPI`, otherwise a no-op stub.
- Risks/study notes: intentionally tiny; callers must not assume ACPI reboot exists or does anything on config-off builds.
