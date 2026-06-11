# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/thermal.c

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/thermal.c`
- Purpose: thermal throttling and temperature reporting integration using Linux thermal and hwmon frameworks.
- Important symbols: cooling-device callbacks, `ath10k_thermal_show_temp()`, `ath10k_thermal_event_temperature()`, `ath10k_thermal_set_throttling()`, and register/unregister helpers.
- Configuration: throttle state is a percentage capped at `ATH10K_THERMAL_THROTTLE_MAX`; quiet-mode period defaults to `ATH10K_QUIET_PERIOD_DEFAULT`; temperature is reported in millidegrees Celsius via hwmon.
- Dependencies: thermal framework, hwmon/sysfs, WMI ops (`pdev_get_temperature`, `pdev_set_quiet_mode`), ath10k core/debug locking and crash flags.
- Integration role: translates user/kernel thermal policy into firmware quiet-mode throttling and exposes firmware temperature reads through sysfs.
- Risks/study notes: temperature reads are synchronous WMI round-trips protected by `conf_mutex` and completion wait. Reads fail when firmware is off or in crash flush. Quiet-mode throttling only works when firmware advertises `WMI_SERVICE_THERM_THROT`.
