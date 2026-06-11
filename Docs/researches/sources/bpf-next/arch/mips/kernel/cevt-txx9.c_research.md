# Research: sources/bpf-next/arch/mips/kernel/cevt-txx9.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/cevt-txx9.c`
- Purpose: Toshiba TXx9 timer clocksource + clockevent implementation.
- Important symbols: `txx9_clocksource`, `txx9_clocksource_init`, `txx9_clock_event_device`, timer state methods, `txx9_clockevent_init`, `txx9_tmr_init`.
- Dependencies/integration: uses MMIO timer registers, `sched_clock`, and generic clocksource/clockevent APIs.
- Risks/study notes: one hardware block serves both clocksource and clockevent roles; initialization order matters because `txx9_tmr_init` hard-resets timer state.
