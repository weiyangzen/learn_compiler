# Research: sources/bpf-next/drivers/rtc/rtc-amlogic-a4.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-amlogic-a4.c`
- Purpose: Amlogic A4/A5 RTC driver supporting binary or Gray-coded stored seconds, alarm, and second-adjust offset correction.
- Important symbols: `aml_rtc_config` (`gray_stored`), `gray_to_binary`/`binary_to_gray`, time/alarm ops, `aml_rtc_read_offset`/`set_offset`, `aml_rtc_init`, `aml_rtc_handler`.
- Dependencies/config: uses MMIO regmap, two clocks (`osc`, `sys`), DT match data for A4 vs A5 behavior, and PM sleep wake IRQ handling.
- Integration role: configures oscillator source (32K or synthesized 24M-derived 32K), registers RTC/alarm/offset capabilities, and exposes wake-capable alarm IRQ.
- Risks/study notes: several operations hard-fail when `rtc_enabled` is false; `set_time` is the path that lazily enables RTC. Offset programming uses insert/swallow-second logic with a reciprocal conversion; valid ranges are constrained by the match counter width.
