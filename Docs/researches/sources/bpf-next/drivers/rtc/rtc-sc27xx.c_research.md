# Research: sources/bpf-next/drivers/rtc/rtc-sc27xx.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-sc27xx.c`
- Purpose/integration: Spreadtrum SC27xx RTC driver over parent regmap, supporting wall clock, “normal” power-on alarm, and auxiliary deep-sleep-only alarm.
- Key symbols/deps: `sprd_rtc_get_secs()/set_secs()` translate split sec/min/hour/day registers to `time64_t`; `sprd_rtc_lock_alarm()` programs SPG lock state and poweroff flag; `sprd_rtc_set_alarm()` selects normal vs auxiliary alarm based on RTC core `aie_timer`; depends on `regmap`, threaded IRQs, OF, RTC core.
- Risks/study notes: behavior depends on always-on vs non-always-on register groups and long update latencies (~125 ms), so polling/flag clearing is correctness-critical; the `valid` flag derives from power-status semantics, not from RTC core validation.
