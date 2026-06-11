# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_hwmon.c

Source group: `group-002500-f03b743402d2`
Grouped report: `Docs/researches/groups/group-002500-f03b743402d2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_hwmon.c`
- Purpose: exposes internal device temperature telemetry through Linux hwmon/sysfs.
- Important symbols: `ice_hwmon_read()` maps hwmon temperature attributes to fields from `struct ice_aqc_get_sensor_reading_resp`; `ice_hwmon_is_visible()` marks them read-only; `ice_hwmon_init()`/`ice_hwmon_exit()` register and unregister the hwmon device.
- Configuration/data mapping: only one `temp` channel is exported, with `input`, `max`, `crit`, and `emergency`. `TEMP_FROM_REG()` converts firmware register units to millidegrees Celsius by multiplying by 1000.
- Dependencies: hwmon core, `ice_aq_get_sensor_reading()`, and sensor capability bits from `pf->hw.dev_caps.supported_sensors`.
- Integration role: optional operational telemetry feature attached to the PF device; only PF0 exports temperature.
- Risks: no caching, so every sysfs read performs an AQ sensor query. Unsupported types/attrs return `-EOPNOTSUPP`. Feature silently stays absent on older firmware or non-primary PFs.
- Study notes: `ice_is_internal_reading_supported()` is the eligibility check; it combines PF index filtering with capability bit `ICE_SENSOR_SUPPORT_E810_INT_TEMP_BIT`.
