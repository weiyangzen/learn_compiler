# Research: sources/bpf-next/drivers/rtc/rtc-max6900.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-max6900.c`
- Purpose: I2C RTC class driver for MAX6900 using custom burst/century transactions and write-protect sequencing.
- Important symbols/configuration: burst read/write commands (`0xbf`/`0xbe`), separate century register access, control register write-protect bit `MAX6900_REG_CT_WP`, post-write idle delay `3ms`.
- Dependencies/integration: raw `i2c_transfer` plus SMBus byte op to clear write protect, RTC core.
- Risks/study notes: driver requires full `I2C_FUNC_I2C`, not just SMBus; weekday is read/written directly without subtracting/adding one, matching chip semantics rather than normalized Linux weekday handling; every write depends on required inter-transfer sleep.
