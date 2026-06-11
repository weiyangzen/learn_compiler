# Research: sources/bpf-next/arch/arm/mach-mmp/time.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mmp/time.c`
- Clocksource and clockevent driver for the MMP timer block. Timer 1 is used as a free-running clocksource/sched_clock, timer 0 comparator as oneshot clockevent; `mmp_dt_init_timer()` obtains clock rate and IRQ from DT and maps the MMIO block.
- Dependencies: `regs-timers.h`, DT clocks/IRQs, and CPU-type helpers for timer source selection. Risks/study notes: timer reads must go through `CVWR` with delay because direct `CR` reads are metastable per the comment.
