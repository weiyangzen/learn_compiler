# Research: sources/bpf-next/drivers/platform/x86/intel/wmi/Kconfig

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/wmi/Kconfig`
Purpose: Kconfig for Intel WMI subdrivers. Important configuration: hidden umbrella `INTEL_WMI`; user-facing modules `INTEL_WMI_SBL_FW_UPDATE` and `INTEL_WMI_THUNDERBOLT`, both gated by `ACPI_WMI` and selecting `INTEL_WMI`. Integration role: decides whether the WMI-specific sources below build and what module names they produce. Study notes: no code logic here, but it defines the public enablement surface and module naming expectations.
