# Research: sources/bpf-next/drivers/rtc/rtc-mt6397.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-mt6397.c`
- Purpose: MediaTek PMIC RTC driver using regmap-backed MFD infrastructure and one-shot alarms.
- Important symbols: `mtk_rtc_write_trigger()`, `__mtk_rtc_read_time()`, `mtk_rtc_irq_handler_thread()`, `struct mt6397_rtc` fields from the included PMIC RTC header.
- Dependencies/integration: child platform device of `mt6397` MFD, shared `regmap`, OF match data selects `wrtgr` register variant, wakeup enabled through threaded IRQ.
- Risks: `set_time()` and `set_alarm()` increment `tm->tm_mon`/`tm_wday` in place; alarm enable path depends on `RTC_IRQ_EN_ONESHOT_AL` semantics and disables alarm after firing in the IRQ thread; range is capped to end of 2027 despite RTC core start time being set to 1968.
- Study notes: reads are mutex-protected and re-read seconds to avoid rollover; `read_alarm()` also derives `pending` from `RTC_PDN2_PWRON_ALARM`, not just current IRQ state.
