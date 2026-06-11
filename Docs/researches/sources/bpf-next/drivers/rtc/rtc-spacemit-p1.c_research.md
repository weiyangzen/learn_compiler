# Research: sources/bpf-next/drivers/rtc/rtc-spacemit-p1.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-spacemit-p1.c`
- Purpose/integration: minimal PMIC child RTC driver for SpacemiT P1 using parent regmap and no alarm/update features.
- Key symbols/deps: `p1_rtc_read_time()` retries until two identical second reads because the documented latch is unreliable; `p1_rtc_set_time()` disables `RTC_EN` while bulk-writing six raw time bytes; probe clears unsupported RTC feature bits and bounds range to 2000-2063.
- Risks/study notes: hardware encoding is nonstandard (`tm_mday - 1`, `tm_year - 100`) and comments note a hardware bug around unstable snapshots; no validation beyond RTC core assumptions is present.
