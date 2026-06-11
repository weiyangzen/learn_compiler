# Research: sources/bpf-next/drivers/rtc/rtc-st-lpc.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-st-lpc.c`
- Purpose/integration: ST LPC-backed RTC driver where the low-power timer acts as both clock source and alarm source.
- Key symbols/deps: `st_rtc_read_time()/set_time()` convert between counter ticks and seconds using `clkrate`, `st_rtc_set_hw_alarm()` programs alarm registers under WDT gate, `rtc->alarm` caches the last programmed alarm in software; depends on DT `st,lpc-mode`, clock, MMIO, IRQ, wake support.
- Risks/study notes: alarm scheduling is relative (`alarm_secs -= now_secs`) and cached state is software-owned, so hardware and software can diverge after resets/resume; `range_max` is derived from `U64_MAX / clkrate`, effectively exposing huge ranges.
