# Research: sources/bpf-next/drivers/hwmon/ultra45_env.c

Source group: `group-001898-816045b4bf7e`
Grouped report: `Docs/researches/groups/group-001898-816045b4bf7e_research.md`

## `sources/bpf-next/drivers/hwmon/ultra45_env.c`
- Purpose: legacy platform hwmon driver for the Ultra45 PIC16F747 environmental monitor, using indirect MMIO access to expose fans, temperatures, status bits, firmware version, and a name string.
- Important symbols: `struct env` contains the MMIO base, spinlock, and hwmon device; `env_read()` / `env_write()` serialize indirect register access through `REG_ADDR` and `REG_DATA`.
- Configuration/integration: `env_probe()` maps the PIC register block from OF resources, creates a custom sysfs group, and registers a hwmon device for compatible `SUNW,ebus-pic16f747-env`.
- Data model: fan registers encode only the high byte of a period counter and are converted through `FAN_PERIOD_TO_RPM`; temperatures are raw signed bytes offset by `64`; status bits come directly from `REG_STAT`.
- Risks/study notes: despite `REG_STAT_BUSY`, `REG_STAT_STALE`, and `REG_STAT_FAULT` definitions, the driver never waits for fresh data or checks fault/busy conditions before reads and writes; the interface is fully legacy/manual sysfs, not the modern `hwmon_ops` model.
