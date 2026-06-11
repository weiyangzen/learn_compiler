# Research: sources/bpf-next/drivers/power/supply/sc27xx_fuel_gauge.c

Source group: `group-003110-45086a98747f`
Grouped report: `Docs/researches/groups/group-003110-45086a98747f_research.md`

## `sources/bpf-next/drivers/power/supply/sc27xx_fuel_gauge.c`
- Spreadtrum SC27xx fuel-gauge driver combining PMIC regmap access, coulomb counter accounting, OCV lookup tables from `power_supply_battery_info`, temperature-compensated internal resistance, NVMEM calibration data, and GPIO-based battery presence.
- The core algorithm is boot-time capacity reconstruction (`sc27xx_fgu_get_boot_capacity()`), then continuous SoC tracking from coulomb counters relative to `init_clbcnt/init_cap`, with capacity sanity correction against OCV tables in `sc27xx_fgu_capacity_calibration()`; suspend/resume selectively enables low-voltage and delta-coulomb interrupts for low-power recalibration.
- Integration/risk notes: requires battery info tables, `sprd,calib-resistance-micro-ohms`, IIO channels `bat-temp` and `charge-vol`, and a battery-detect GPIO. A visible design quirk is `sc27xx_fgu_get_status()` iterating a fixed charger-name list and effectively keeping the last successful charger status, which is fragile if multiple named supplies exist.
