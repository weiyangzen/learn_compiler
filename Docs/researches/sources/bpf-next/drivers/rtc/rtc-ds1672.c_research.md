# Research: sources/bpf-next/drivers/rtc/rtc-ds1672.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ds1672.c`
Purpose: minimal I2C RTC driver for the DS1672 counter-based clock. Important symbols: register constants `DS1672_REG_CNT_BASE`/`DS1672_REG_CONTROL`, direct `i2c_transfer()` sequences in `ds1672_read_time()`, and `rtc_tm_to_time64()`/`rtc_time64_to_tm()` because the chip stores a 32-bit seconds counter rather than BCD fields. Dependencies/integration: I2C adapter functionality check, RTC core, OF/I2C ID matching. Risks/study notes: no alarms, trickle charger, or control features beyond clearing `EOSC` on `set_time()`; if the oscillator-disable bit is set, reads fail with `-EINVAL` until userspace writes time; time range is capped at `U32_MAX` seconds.
