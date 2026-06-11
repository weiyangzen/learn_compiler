# Research: sources/bpf-next/drivers/thermal/broadcom/bcm2711_thermal.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/broadcom/bcm2711_thermal.c`
- Purpose: Broadcom BCM2711 AVS RO temperature reader using syscon regmap and thermal-zone slope/offset properties.
- Important symbols: `AVS_RO_TEMP_STATUS`, validity/data masks, `struct bcm2711_thermal_priv`, `bcm2711_get_temp()`, OF match for `"brcm,bcm2711-thermal"`.
- Dependencies/integration: parent node must be a syscon; the driver registers one OF thermal zone and then exposes hwmon via `thermal_add_hwmon_sysfs()`.
- Risks/study notes: conversion is deliberately simple (`temp = slope * code + offset`) and depends on DT calibration data; probe assumes the parent of the device node is the right syscon provider.
