# Research: sources/bpf-next/arch/mips/kernel/cevt-sb1250.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/cevt-sb1250.c`
- Purpose: SB1250 per-CPU timer clockevent driver, closely related to BCM1480 variant.
- Important symbols: shutdown/periodic/next_event methods, `sibyte_counter_handler`, per-CPU clockevent/name storage, `sb1250_clockevent_init`.
- Dependencies/integration: uses SB1250 SCD timer and interrupt map registers plus Linux clockevents/IRQ APIs.
- Risks/study notes: `BUG_ON(cpu > 2)` because timer 3 is reserved as HPT; unlike BCM1480, only CPUs 0-2 get event timers in the visible design.
