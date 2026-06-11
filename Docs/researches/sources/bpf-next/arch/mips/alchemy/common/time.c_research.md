# Research: sources/bpf-next/arch/mips/alchemy/common/time.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/alchemy/common/time.c`
Purpose: installs a 32.768 kHz counter-based clocksource/clockevent on Alchemy when firmware has enabled the RTC-style counters.

Important symbols/configuration: `au1x_counter1_clocksource` reads `AU1000_SYS_RTCREAD`; `au1x_rtcmatch2_clockdev` is a oneshot clockevent using `AU1000_SYS_RTCMATCH2`; `alchemy_time_init()` verifies `SYS_CNTRL_E0 | SYS_CNTRL_32S`, resets trim/counter state, registers the clocksource/event, and requests the `RTC_MATCH2` IRQ chosen from `alchemy_m2inttab`.

Dependencies: Linux clocksource/clockevents, Alchemy syscounter registers, and per-CPU `RTC_MATCH2` IRQ numbers.

Integration role: `plat_time_init()` selects the IRQ for the active CPU and disables `cpu_wait` fallback if the counter path is unavailable, because wait mode is incompatible with the generic r4k timer fallback.

Risks: hardware-detection comments already note `32S` can be sticky; the code uses bounded spin loops and silently falls back if timeouts expire; IRQ request failure only logs an error after clockevent registration.

Study notes: this file explains why low-power idle support depends on the 32 kHz counters. Read alongside PM code for wait/sleep interactions.
