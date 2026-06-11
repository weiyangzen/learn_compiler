# Research: sources/bpf-next/drivers/acpi/dptf/Kconfig

Source group: `group-001031-c2b46ce883b1`
Grouped report: `Docs/researches/groups/group-001031-c2b46ce883b1_research.md`

## `sources/bpf-next/drivers/acpi/dptf/Kconfig`
- Defines the `ACPI_DPTF` menu on `X86` and two child tristates: `DPTF_POWER` and `DPTF_PCH_FIVR`, both defaulting to modules.
- Configuration meaning is explicit in help text: `DPTF_POWER` exposes platform/battery power telemetry participants, while `DPTF_PCH_FIVR` exposes PCH FIVR frequency controls.
- Integration/study note: this file is the build-time gate for the DPTF subtree; only these two participant drivers are visible in this prompt.
