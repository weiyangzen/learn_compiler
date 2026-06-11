# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/Kconfig

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/Kconfig`
- Purpose: config for Intel PMC core and its SSRAM telemetry helper.
- Important configuration: `INTEL_PMC_CORE` depends on PCI, ACPI, and PMT telemetry; selects `INTEL_PMC_SSRAM_TELEMETRY`.
- Integration role: enables the primary PMC debug/power-management driver plus hidden SSRAM telemetry support.
- Risks/study notes: the help text shows this is a broad platform facility, not a single-feature driver.
