# Research: sources/bpf-next/drivers/rtc/rtc-ab-eoz9.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ab-eoz9.c`
- Purpose: Abracon EOZ9 RTC driver with alarm support, validity checking, trickle-charge configuration from DT, and optional hwmon temperature exposure.
- Important symbols: `abeoz9_check_validity`, `abeoz9_reset_validity`, `abeoz9_rtc_get_time`, `abeoz9_rtc_set_time`, alarm ops, `abeoz9_rtc_setup`, `abeoz9_hwmon_register`, `rtc_ops`.
- Dependencies/config: uses `regmap`, I2C, BCD/bitfield helpers, OF properties (`trickle-resistor-ohms`), optional `CONFIG_HWMON`.
- Integration role: initializes control/EEPROM settings, exposes RTC and optionally hwmon temperature, and only advertises `RTC_FEATURE_ALARM` when IRQ or wakeup capability is present.
- Risks/study notes: alarm read/set visibly handles only sec/min/hour/mday, leaving other date fields partially unspecified. `clear_bit(RTC_FEATURE_ALARM, ...)` is undone later only when IRQ/wakeup is available, so capability is runtime-conditional. Validity flags make reads fail until power/voltage fault state is cleared by setting time.
