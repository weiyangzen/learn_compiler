# Research: sources/bpf-next/drivers/rtc/rtc-tps6586x.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-tps6586x.c`
- Purpose/integration: TI TPS6586x PMIC RTC child driver using parent MFD register accessors, with basic time/alarm support.
- Key symbols/deps: RTC counts in 1 kHz ticks, so `read_time/set_time` shift seconds by 10 bits; `set_alarm()` programs only a 14-bit-second-range alarm window and clamps too-far alarms by forcing an already-expired value; depends on `tps6586x_*` MFD helpers, threaded IRQs, PM sleep.
- Risks/study notes: alarm horizon is very limited (`0x3FFF` seconds) and the “too far” fallback intentionally causes nonfuture programming; start time is anchored to 2009 and `set_start_time` is enabled, which affects RTC core interpretation.
