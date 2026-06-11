# Research: sources/bpf-next/arch/mips/dec/time.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/time.c`
Purpose: DEC RTC access plus timer/clocksource/clockevent initialization. Key symbols: `read_persistent_clock64()`, `update_persistent_clock64()`, `plat_time_init()`, `RTC_DEC_YEAR`, `dec_ioasic_clocksource_init()`, `ds1287_clockevent_init()`. Dependencies/integration: uses MC146818/DS1287 RTC, MIPS CP0 count, optional I/O ASIC clocksource, and DEC IRQ mapping for the RTC interrupt. Risks/study: year is reconstructed from a spare RTC byte because PROM resets the visible year to 72/73; RTC update only adjusts minutes/seconds when drift is under 30 minutes; R4k count erratum forces clocksource/event tradeoffs.
