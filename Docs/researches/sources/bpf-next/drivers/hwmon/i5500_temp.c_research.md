# Research: sources/bpf-next/drivers/hwmon/i5500_temp.c

Source group: `group-001884-b9e28aaead2b`
Grouped report: `Docs/researches/groups/group-001884-b9e28aaead2b_research.md`

## `sources/bpf-next/drivers/hwmon/i5500_temp.c`
Purpose: PCI hwmon driver for the Intel 5500/5520/X58 chipset thermal sensor block.

Important symbols/configuration: register offsets `REG_TSTHR*`, `REG_TSFSC`, `REG_CTSTS`, and `REG_TSTIMER`; `i5500_read()` exposes one temperature channel with input/max/hysteresis/critical and two alarm flags; temperature resolution is 0.5°C, reflected by `* 500` scaling.

Dependencies/integration: reads PCI config-space registers directly and registers with the modern hwmon core using a small `hwmon_chip_info`. It also sets `HWMON_C_REGISTER_TZ`, so the hwmon core may auto-register the temperature with the thermal subsystem.

Risks: probe rejects hardware if the sensor appears disabled by checking one status byte and one timer value; that heuristic is chipset-specific. There is no write path, so limits/alarms are read-only. The sensor math depends on signed `TSFSC` offset interpretation.

Study notes: concise example of a PCI config-space hwmon driver with no caching. The read callback directly mirrors datasheet fields.
