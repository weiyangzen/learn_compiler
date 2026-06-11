# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_hwmon.c

Source group: `group-002585-b94cd0d86a58`
Grouped report: `Docs/researches/groups/group-002585-b94cd0d86a58_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_hwmon.c`
- Purpose: registers a minimal `hwmon` device exposing temperature and voltage readings through the driver’s MAC/sensor abstraction.
- Important symbols/configuration: `fbnic_hwmon_sensor_id()` maps hwmon sensor type to driver sensor ID (`FBNIC_SENSOR_TEMP`, `FBNIC_SENSOR_VOLTAGE`); `fbnic_hwmon_is_visible()` exposes only read-only input attributes; `fbnic_hwmon_read()` delegates to `fbd->mac->get_sensor()`.
- Dependencies: `CONFIG_HWMON`, hwmon core APIs, and MAC sensor support declared outside this file.
- Integration role: this is a thin adapter from generic hwmon sysfs to the device-specific sensor acquisition path, which likely reaches firmware or MAC-specific hardware logic through `fbd->mac`.
- Risks: only two sensor classes are supported; unsupported types return `-EOPNOTSUPP`. Registration failure is downgraded to `dev_notice`, so monitoring can be absent without probe failure.
- Study notes: this file is intentionally small; the meaningful behavior is in the MAC backend selected elsewhere.
