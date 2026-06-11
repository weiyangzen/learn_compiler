# Research: sources/bpf-next/drivers/power/supply/cw2015_battery.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/cw2015_battery.c`
- I2C/regmap fuel-gauge driver for CellWise CW2013/CW2015 chips, with optional battery-profile upload, periodic ordered-workqueue polling, and power-supply properties derived from SoC/voltage/time-to-empty plus battery-info metadata.
- Key pieces are `cw_init()` / `cw_update_profile()` for profile management, `cw_get_soc()` for invalid-reading recovery and stuck-while-charging resets, and `cw_bat_work()` which refreshes SoC, voltage, supply state, derived status, and time-to-empty before rescheduling itself.
- Integration uses DT properties `cellwise,battery-profile` and `cellwise,monitor-interval-ms`, `power_supply_am_i_supplied()`, and optional `power_supply_battery_info`; risks include a suspicious alert-threshold write in `cw_init()` (`reg_val |= ~CW2015_ATHD(...)`), estimated charge/current properties based on design capacity rather than gauge-native counters, and recovery paths that hide repeated read failures behind cached values.
