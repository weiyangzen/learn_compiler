# Research: sources/bpf-next/drivers/rtc/rtc-mv.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-mv.c`
- Purpose: Marvell SoC internal RTC driver using packed BCD time/date and optional alarm IRQ support.
- Important symbols: register offsets `RTC_*_REG_OFFS`, `RTC_ALARM_VALID`, `struct rtc_plat_data`, `mv_rtc_{read,set}_{time,alarm}()`.
- Dependencies/integration: platform MMIO, optional clock, optional IRQ; OF match `marvell,orion-rtc`.
- Risks: 12-hour hardware mode is rejected at probe and unsupported; read paths do not re-read for rollover consistency; alarm capability is disabled in RTC features when no IRQ is present even though registers are still writable.
- Study notes: alarm fields support per-field validity bits, allowing “don’t care” matching; probe also checks that the RTC is actually ticking by sampling a known reset value.
