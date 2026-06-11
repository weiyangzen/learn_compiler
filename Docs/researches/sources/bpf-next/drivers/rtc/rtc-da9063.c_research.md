# Research: sources/bpf-next/drivers/rtc/rtc-da9063.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-da9063.c`
- Purpose: shared RTC driver for DA9063/DA9062 variants, abstracting chip register-layout differences behind a compatibility config table.
- Important symbols/config: `struct da9063_compatible_rtc_regmap` describes per-variant register addresses/masks; conversion helpers map raw fields to `rtc_time`; `rtc_sync` plus cached `alarm_time` compensates for a post-alarm synchronization delay.
- Dependencies/integration/risk notes: depends on parent regmap, OF compatible matching, optional alarm IRQ/wake IRQ, and RTC core; alarm register layout differs between variants (`rtc_data_start`, `rtc_alarm_len`), including minute-only alarm capability; the config-table pattern is the main study point because it drives most control flow.
