# Research: sources/bpf-next/drivers/hwmon/cros_ec_hwmon.c

Source group: `group-001881-f6a301f7312c`
Grouped report: `Docs/researches/groups/group-001881-f6a301f7312c_research.md`

## `sources/bpf-next/drivers/hwmon/cros_ec_hwmon.c`
- Purpose: ChromeOS EC hwmon bridge exposing EC-backed fan, PWM, target RPM, and temperature/threshold data, and optionally registering thermal cooling devices for writable fan control.
- Important symbols/config: EC memory-map readers for basic fan/temp data, EC commands for PWM duty and auto/manual mode, `usable_fans`/`temp_sensor_names[]` discovery in probe, and suspend/resume logic preserving manual fan settings because the EC resets them to auto on suspend.
- Integration/risk/study notes: depends on the parent `cros_ec_device`, EC command-version probing, hwmon, and optional `CONFIG_THERMAL`. Risks are mixed sources of truth (memmap vs command APIs), partial platform support for thresholds/fan control, and manual-mode restoration best effort only if suspend-time reads succeeded.
