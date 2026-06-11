# Research: sources/bpf-next/arch/m68k/atari/time.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/atari/time.c`
- Purpose: Atari scheduler clock, clocksource, and RTC support for MFP timer C, MSTE RTC, and TT RTC.
- Important symbols: exported `rtc_lock`, `atari_sched_init()`, clocksource `atari_clk`, IRQ handler `mfp_timer_c_handler()`, and RTC accessors `atari_mste_hwclk()` / `atari_tt_hwclk()`.
- Dependencies: MFP timer registers, RTC chip register conventions, BCD helpers, and machine hooks from `config_atari()`.
- Integration role: provides the periodic tick, monotonic clocksource, and platform `mach_hwclk` backends.
- Risks/study notes: clocksource relies on `last_timer_count` monotonic filtering and comments note pending-interrupt edge cases. TT RTC access uses polling around `RTC_UIP` and sets `RTC_SET` under local IRQ disable; incorrect timing here can corrupt RTC reads/writes.
