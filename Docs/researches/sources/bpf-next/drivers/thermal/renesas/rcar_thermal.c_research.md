# Research: sources/bpf-next/drivers/thermal/renesas/rcar_thermal.c

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/renesas/rcar_thermal.c`
- Purpose: older Renesas R-Car THS/TSC driver supporting multiple chip generations with either legacy non-OF thermal zones or OF-registered zones, plus IRQ or polling operation.
- Important symbols/configuration: `rcar_thermal_chip` capability table (`use_of_thermal`, `has_filonoff`, `irq_per_ch`, `needs_suspend_resume`, `ctemp_bands`); common-vs-per-sensor register helpers; `rcar_thermal_update_temp()`; delayed-work IRQ debouncing; fixed fallback critical trip array.
- Dependencies/integration: platform MMIO/IRQs, runtime PM, Linux thermal framework, optional hwmon sysfs, and common interrupt registers when IRQ support exists.
- Risks/study notes: temperature conversion differs by `ctemp_bands`, so compatible selection changes reported values; older non-OF mode registers a hardcoded 90 C critical trip; suspend/resume handling is only required for the Gen3-flavored compatibility path in this driver.
