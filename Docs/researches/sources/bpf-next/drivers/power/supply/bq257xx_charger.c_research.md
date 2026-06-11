# Research: sources/bpf-next/drivers/power/supply/bq257xx_charger.c

Source group: `group-003103-35ed372b273f`
Grouped report: `Docs/researches/groups/group-003103-35ed372b273f_research.md`

## `sources/bpf-next/drivers/power/supply/bq257xx_charger.c`
- Purpose: platform-side charger subdriver for the BQ257XX MFD, currently wired to BQ25703 behavior, exposing one USB power-supply with charge/input limit control, battery telemetry reads, and supplier USB-type awareness.
- Important symbols/config: `struct bq257xx_chip_info` defines hardware hooks; `struct bq257xx_chg` caches charger state/fault booleans and DT-/battery-derived maxima; BQ25703-specific helpers implement state reads, current/voltage conversions, min-system-voltage programming, and ADC/low-power/watchdog initialization. Firmware input comes from battery info (`voltage_min_design_uv`, `constant_charge_voltage_max_uv`, `constant_charge_current_max_ua`) plus optional `input-current-limit-microamp`.
- Dependencies: parent `struct bq257xx_device` and register definitions from `<linux/mfd/bq257xx.h>`, platform-driver/MFD model, regmap, power-supply core, property API, threaded IRQ.
- Integration role: the driver is not standalone I2C; it binds as a platform child of the MFD, reuses the parent regmap/client IRQ, registers a charger supply, initializes limits/ADC/watchdog/low-power state, and reacts to external supplier changes by adjusting input current and reprogramming charge settings, especially for PD-class supplies.
- Risks: only BQ25703 support is present even though the filename is generic; `bq257xx_parse_dt()` calls `power_supply_get_battery_info()` on `pdata->charger`, so probe order/availability of battery info is critical; IRQ registration error path logs with `dev_err_probe()` but does not forcibly fail after the call unless `ret` remains negative on return.
- Study notes: the important design split is MFD parent vs charger child. This file assumes charger state and USB-type policy can be derived from the power-supply supplier graph rather than from a dedicated BC1.2 detector inside the charger.
