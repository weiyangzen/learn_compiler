# Research: sources/bpf-next/drivers/mfd/intel_pmc_bxt.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/intel_pmc_bxt.c`
Purpose: Broxton PMC MFD driver that slices one ACPI-exposed PMC device into IPC, watchdog, P-unit IPC, telemetry, and sysfs control surfaces.  
Important symbols/configuration: exported helpers `intel_pmc_gcr_read64()`, `intel_pmc_gcr_update()`, `intel_pmc_s0ix_counter_read()`, sysfs write-only controls `simplecmd` and `northpeak`, resource partitioning in `intel_pmc_get_resources()`, and child cells `punit`, `tco`, `telem`.  
Dependencies/integration: depends on Intel SCU IPC registration, platform resources laid out by firmware/IFWI, ACPI `INT34D2`, and child drivers like `"intel_punit_ipc"`, `"iTCO_wdt"`, `"intel_telemetry"`.  
Risks/study notes: resource indices are contract-heavy and firmware-specific; several resources are optional, so platform variation matters.
