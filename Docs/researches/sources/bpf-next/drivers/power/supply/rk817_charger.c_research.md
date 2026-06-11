# Research: sources/bpf-next/drivers/power/supply/rk817_charger.c

Source group: `group-003109-b1ddf4c7bba8`
Grouped report: `Docs/researches/groups/group-003109-b1ddf4c7bba8_research.md`

## `sources/bpf-next/drivers/power/supply/rk817_charger.c`
- Purpose: Rockchip RK817 battery/charger driver combining charger control, fuel-gauge style state-of-charge tracking, ADC calibration, and BSP-compatible NVRAM persistence.
- Important symbols/config: `struct rk817_charger`; ADC/charge conversion macros (`ADC_TO_CURRENT`, `CHARGE_TO_ADC`, `ADC_TO_CHARGE_UAH`); `rk817_battery_init()` programs charger thresholds and current/voltage limits from battery info; `rk817_read_props()` refreshes all live battery/charger fields; delayed work polls every 8 seconds.
- Dependencies/integration: depends on `struct rk808`/`regmap` from MFD, a `charger` child DT node, battery info properties, platform IRQs for plug-in/plug-out, and PM suspend/resume hooks.
- Risks: this driver mirrors vendor behavior heavily and ignores many `regmap_*` return values during normal refresh/calibration, so transient bus failures can silently skew cached state; the SOC comments/use are thousandths of a percent, but `rk817_read_battery_nvram_values()` clamps `soc` to `10000`, which is inconsistent with the rest of the file where full is `100000`; unplug IRQ handler rewrites input-limit registers because hardware apparently resets them, so missed IRQs could leave limits wrong.
- Study notes: the most important logic is boot-time reconstruction of SOC/full-charge capacity in `rk817_read_or_set_full_charge_on_boot()` and full-charge recalibration in `rk817_bat_calib_cap()`. The code is as much persistence/recovery logic as charger control.
