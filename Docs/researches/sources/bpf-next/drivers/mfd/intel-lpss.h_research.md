# Research: sources/bpf-next/drivers/mfd/intel-lpss.h

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/intel-lpss.h`
Purpose: shared interface for LPSS transport drivers and core.  
Important symbols/configuration: quirk flags `QUIRK_IGNORE_RESOURCE_CONFLICTS` and `QUIRK_CLOCK_DIVIDER_UNITY`; `struct intel_lpss_platform_info` carries resource pointers, clock metadata, quirks, and software-node pointer; exports `intel_lpss_probe/remove` and `intel_lpss_pm_ops`.  
Dependencies/integration/risk: small but central ABI between `intel-lpss-acpi.c`, `intel-lpss-pci.c`, and the core; study how `quirks`, `clk_con_id`, and `swnode` are consumed in `intel-lpss.c`.
