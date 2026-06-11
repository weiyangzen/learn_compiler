# Research: sources/bpf-next/drivers/rtc/rtc-mc13xxx.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-mc13xxx.c`
- Purpose: Freescale MC13xxx PMIC RTC driver using separate day and seconds registers, with validity tracking and alarm IRQ support.
- Important symbols/configuration: `priv->valid` gates reads until time is successfully set after reset IRQ; day/seconds split across `MC13XXX_RTCDAY` and `MC13XXX_RTCTOD`; alarm stored in `RTCDAYA`/`RTCTODA`.
- Dependencies/integration: parent MC13xxx MFD lock/register/IRQ APIs, RTC core.
- Risks/study notes: `set_time()` temporarily invalidates alarm seconds to avoid false trigger during multi-register update; reset IRQ marks RTC invalid until time is reprogrammed; range is limited by 15-bit day counter.
