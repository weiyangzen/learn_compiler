# Research: sources/bpf-next/drivers/rtc/rtc-mt7622.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-mt7622.c`
- Purpose: MediaTek SoC RTC driver with explicit unlock/protection sequence, simple alarm, and wakeup support.
- Important symbols: `MTK_RTC_TREG()` macro family, year validity macros `MTK_RTC_TM_YR_*`, `mtk_rtc_hw_init()`, `mtk_rtc_get_alarm_or_time()`, `mtk_rtc_alarmirq()`.
- Dependencies/integration: platform MMIO + `rtc` clock + IRQ, OF matches `mediatek,mt7622-rtc` and `mediatek,soc-rtc`.
- Risks: `set_alarm()` always writes `RTC_AL_ALL`, so it appears to enable alarms regardless of `wkalrm->enabled`; supported years are intentionally limited to 2001-2099, excluding 2000; no dedicated `alarm_irq_enable` callback is exposed.
- Study notes: time/alarm registers are per-field and read with a second-stability loop; alarm IRQ handler disables alarm by zeroing `MTK_RTC_AL_CTL` before acknowledging status.
