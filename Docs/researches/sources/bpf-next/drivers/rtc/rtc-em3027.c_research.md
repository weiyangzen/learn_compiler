# Research: sources/bpf-next/drivers/rtc/rtc-em3027.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-em3027.c`
Purpose: minimal I2C RTC driver for the EM3027 watch registers. Important symbols: simple register block constants, two-message `i2c_transfer()` read path, 8-byte write path beginning at `EM3027_REG_WATCH_SEC`, and direct registration via `devm_rtc_device_register()`. Dependencies/integration: I2C core, OF matching, RTC core. Risks/study notes: alarm/status/control registers are defined but unused, so the implementation is time-only; year handling is fixed to 20xx via `tm_year + 100`; no validation or battery-state reporting is present.
