# Research: sources/bpf-next/drivers/power/supply/88pm860x_battery.c

Source group: `group-003100-dde77b98c11f`
Grouped report: `Docs/researches/groups/group-003100-dde77b98c11f_research.md`

## `sources/bpf-next/drivers/power/supply/88pm860x_battery.c`
- Purpose: Marvell 88PM860x battery monitor/fuel-gauge style driver exposing battery presence, capacity, voltage, current, and temperature through the power-supply class.
- Important symbols: `struct pm860x_battery_info` stores PMIC handles, IRQs, calibration data, and cached SOC state; `measure_*()` helpers decode PMIC registers; `calc_ocv()`, `calc_soc()`, `calc_capacity()` combine OCV and coulomb-counter accounting; `pm860x_init_battery()` programs PMIC measurement paths and restores SOC from RTC-backed registers.
- Dependencies/configuration: depends on `linux/mfd/88pm860x.h`, platform IRQs, power-supply core, and `BATTERY_88PM860X` Kconfig. Charger coupling is explicit through `POWER_SUPPLY_PROP_CHARGE_FULL` and `external_power_changed`.
- Integration role: registers PSU `"battery-monitor"`; the charger driver looks it up by name and uses its properties for FSM decisions, full-charge notification, and temperature gating.
- Risks: `measure_vbatt()` sleep-mode path computes `ret = ...` but then uses `*data` in the conversion, which looks like a real bug/uninitialized-value path. `calc_ccnt()` reads `CCNT_SNEG` but never stores it in `ccnt->sneg`. `pm860x_init_battery()` runs before probe fills default `max_capacity`/`resistor`, so startup SOC/OCV compensation initially uses zeroed defaults. `set_charger_current()` does not validate `pm860x_reg_read()` failure before deriving `*old`.
- Study notes: this is an old-style mixed estimation driver: OCV lookup from `array_soc`, RTC-persisted SOC, and cumulative coulomb counting are all blended, with extra heuristics near low voltage and during discharge.
