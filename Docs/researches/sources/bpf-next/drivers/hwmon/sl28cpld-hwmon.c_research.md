# Research: sources/bpf-next/drivers/hwmon/sl28cpld-hwmon.c

Source group: `group-001897-6ee6ed50d37f`
Grouped report: `Docs/researches/groups/group-001897-6ee6ed50d37f_research.md`

## `sources/bpf-next/drivers/hwmon/sl28cpld-hwmon.c`
- Purpose: simple regmap-backed hwmon frontend for a Kontron SL28 CPLD fan counter.
- Important symbols: `sl28cpld_hwmon_read()` reads one register, interprets `FAN_SCALE_X8`, extracts the 7-bit value, and converts the 1-second count to RPM assuming 2 pulses/revolution.
- Dependencies/integration: Requires a parent device exposing a `regmap` and a child `reg` property giving the offset; registers one read-only fan channel via `devm_hwmon_device_register_with_info()`.
- Risks/study notes: The pulse-per-revolution assumption is fixed in code; only `hwmon_fan_input` is supported; visibility is globally hard-coded to `0444`.
