# Research: sources/bpf-next/drivers/rtc/rtc-isl1208.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-isl1208.c`
Purpose: multi-chip I2C RTC driver for ISL1208/1209/1218/1219/RAA215300 variants, supporting time, alarms, small NVRAM, trim/user sysfs, optional tamper detection, and optional timestamp export. Important symbols: per-chip capability table `struct isl1208_config`, raw block helpers `isl1208_i2c_{read,set}_regs()`, trim/user accessors, alarm toggling via `ISL1208_REG_INT_ALME`, tamper/timestamp sysfs (`timestamp0`), and shared threaded IRQ handler `isl1208_rtc_interrupt()`. Dependencies/integration: I2C SMBus block ops, RTC core, nvmem, sysfs groups, OF/I2C match data, optional IRQ wake. Risks/study notes: alarm IRQ handling includes deliberate sleeps/retries because the chip keeps `INT#` asserted and may NAK immediate reads; when no IRQ is present the driver clears `RTC_FEATURE_UPDATE_INTERRUPT` rather than alarm capability, which may not reflect the actual missing feature; variant behavior depends on config flags like `has_tamper`, `has_timestamp`, and `has_inverted_osc_bit`.
