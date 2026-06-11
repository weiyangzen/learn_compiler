# Research: sources/bpf-next/arch/mips/cobalt/rtc.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cobalt/rtc.c`
- Purpose: registers the RTC CMOS device with fixed IO ports and IRQ.
- Important symbols: IO resource `0x70-0x77`, IRQ `RTC_IRQ`, device name `"rtc_cmos"`, initcall `cobalt_rtc_add`.
- Dependencies/config: MC146818 RTC definitions and platform-device core.
- Integration role: legacy platform-device publication for the standard RTC driver.
- Risks: fixed legacy resources only.
- Study notes: mirrors the classic PC RTC mapping.
