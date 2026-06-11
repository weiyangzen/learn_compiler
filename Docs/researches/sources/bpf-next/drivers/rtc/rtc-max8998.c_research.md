# Research: sources/bpf-next/drivers/rtc/rtc-max8998.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-max8998.c`
- Purpose: MAX8998/LP3974 RTC driver with alarm0 support and optional LP3974 delay workaround.
- Important symbols/configuration: BCD conversion helpers, alarm config register `MAX8998_ALARM0_CONF`, bug flag `lp3974_bug_workaround` from platform data `rtc_delay`.
- Dependencies/integration: parent MAX8998 MFD, optional IRQ domain mapping for alarm IRQ, RTC core.
- Risks/study notes: workaround path inserts 2-second sleeps after RTC/alarm writes and changes alarm config from `0x77` to `0x57`, specifically avoiding month matching due to silicon bug; month conversion appears to use raw `tm_mon` in `max8998_tm_to_data()`, so code depends on chip/higher-layer expectations and is worth double-checking.
