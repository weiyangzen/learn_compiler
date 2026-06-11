# Research: sources/bpf-next/drivers/hwmon/ina2xx.c

Source group: `group-001885-2bec64a69f0d`
Grouped report: `Docs/researches/groups/group-001885-2bec64a69f0d_research.md`

## `sources/bpf-next/drivers/hwmon/ina2xx.c`
- Purpose: shared hwmon driver for INA219/226/234/260 and SY24655-compatible monitors, with configurable shunt resistor handling, alert limits, optional update interval, and SY24655 average-power support.
- Important symbols/config: chip behavior is table-driven via `struct ina2xx_config`; `ina2xx_set_shunt()` fixes `current_lsb_uA * rshunt` so calibration stays stable; `ina2xx_read_init()` includes a reinitialization path if calibration appears lost after reset/power-cycle.
- Dependencies/integration: uses regmap with Maple caching, optional `vs` regulator enable, hwmon-with-info callbacks, and an extra sysfs group exposing `shunt_resistor` for external-shunt parts.
- Risks/study notes: alert programming is single-function-at-a-time in practice because `ina226_alert_limit_write()` clears all alert-config bits before enabling one mask; current readings intentionally derive from shunt-voltage semantics rather than trusting the current register; SY24655 power averaging depends on a custom 48-bit block read path outside regmap.
