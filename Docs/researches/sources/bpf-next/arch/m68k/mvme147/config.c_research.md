# Research: sources/bpf-next/arch/m68k/mvme147/config.c

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/m68k/mvme147/config.c`
Purpose: MVME147 board setup for bootinfo filtering, reset, IRQ/timer init, RTC platform device registration, and SCC console output. Important symbols are `mvme147_parse_bootinfo`, `config_mvme147`, `mvme147_platform_init`, timer IRQ/clocksource setup via PCC timer 1, and `mvme147_scc_write`; dependencies include board registers from `mvme147hw.h`, generic `mach_*` hooks, `m48t59` platform data, and low-level `in_8/out_8`. Risks are direct MMIO magic addresses/timing and non-returning reset path; study the timer preload math and SCC poll/write sequence.
