# Research: sources/bpf-next/drivers/rtc/rtc-nxp-bbnsm.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-nxp-bbnsm.c`
- Purpose: NXP BBNSM RTC driver backed by a syscon regmap for i.MX93 secure backup domain registers.
- Important symbols: `BBNSM_*` register offsets, `bbnsm_read_counter()`, `CNTR_TO_SECS_SH`, alarm/event bits, `bbnsm_rtc_irq_handler()`.
- Dependencies/integration: platform child using parent syscon regmap (`syscon_node_to_regmap(np->parent)`), IRQ wake support via `devm_pm_set_wake_irq()`.
- Risks: hardware appears to have a wider counter, but `bbnsm_read_counter()` truncates to `u32` and range is capped at `U32_MAX`; `bbnsm_rtc_set_alarm()` uses `regmap_update_bits(..., TA_EN, TA_EN)` while comment says “disable the alarm”; `alarm_irq_enable()` writes `TA_EN`/`TA_DIS` values into `BBNSM_INT_EN` instead of the distinct `TA_INT_EN` macro.
- Study notes: seconds are derived from a 47-bit counter by dropping 15 fractional bits; read path retries until two consecutive reconstructed values match.
