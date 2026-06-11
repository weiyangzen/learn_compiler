# Research: sources/bpf-next/drivers/rtc/rtc-test.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-test.c`
- Purpose/integration: synthetic platform RTC test driver that instantiates three in-kernel devices, one without alarm support and two with timer-based alarms.
- Key symbols/deps: `rtc_test_data` stores a software `offset` from real time plus a `timer_list` alarm, `test_rtc_set_alarm()` maps RTC alarm times to jiffies, and `test_init()` allocates/adds multiple platform devices under one driver.
- Risks/study notes: purely software emulation, so it is useful for RTC core behavior rather than hardware quirks; alarm expiration is clamped to `U32_MAX` jiffies and uses real-time offset arithmetic, which can skew long alarms.
