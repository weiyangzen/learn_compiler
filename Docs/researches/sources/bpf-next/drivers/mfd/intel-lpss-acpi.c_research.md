# Research: sources/bpf-next/drivers/mfd/intel-lpss-acpi.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/intel-lpss-acpi.c`
Purpose: ACPI transport wrapper for Intel LPSS controllers; it maps ACPI IDs to `intel_lpss_platform_info` presets and hands resource discovery off to the shared LPSS core.  
Important symbols/configuration: per-platform `property_entry`/`software_node` tables encode SPI type, UART register layout, and I2C timing; `intel_lpss_acpi_ids[]` binds many ACPI HIDs to `spt_*`, `bxt_*`, `apl_*`, and `cnl_*` descriptors.  
Dependencies/integration/risk: depends on `intel_lpss_probe()`, `intel_lpss_remove()`, and exported `intel_lpss_pm_ops`; probe clones static info, fills `mem`/`irq`, then enables runtime PM. Main risk is correctness of ACPI ID to timing/clock mapping, since this file hardcodes per-SoC properties with little validation.
