# Research: sources/bpf-next/drivers/hwmon/sparx5-temp.c

Source group: `group-001897-6ee6ed50d37f`
Grouped report: `Docs/researches/groups/group-001897-6ee6ed50d37f_research.md`

## `sources/bpf-next/drivers/hwmon/sparx5-temp.c`
- Purpose: MMIO/clock-backed hwmon temperature driver for the Microchip Sparx5 SoC thermal sensor.
- Important symbols: `s5_temp_enable()` programs `TEMP_CFG_CYCLES` from the clock rate and sets `TEMP_CFG_ENA`; `s5_read()` reads `TEMP_STAT`, requires `TEMP_STAT_VALID`, and applies the datasheet temperature formula.
- Dependencies/integration: Probe maps one platform resource, enables the clock, initializes the sensor, and registers one hwmon temp channel plus `HWMON_C_REGISTER_TZ`.
- Risks/study notes: Read path returns `-EAGAIN` until the valid bit is set; there is no explicit shutdown/suspend handling; all scaling is derived from the register documentation in comments.
