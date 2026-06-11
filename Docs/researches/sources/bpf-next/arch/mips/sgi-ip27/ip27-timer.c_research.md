# Research: sources/bpf-next/arch/mips/sgi-ip27/ip27-timer.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-timer.c`
- Purpose: HUB real-time counter support as both a clocksource and per-CPU clockevent on IP27.
- Key symbols: `rt_next_event()`, per-CPU `hub_rt_clockevent`, `hub_rt_counter_handler()`, `hub_rt_clocksource`, `hub_rt_clock_event_init()`, `hub_rt_clocksource_init()`, `hub_rtc_init()`, `plat_time_init()`.
- Dependencies/integration: programs Hub compare/pending registers, registers a 52-bit clocksource and sched_clock, and installs a per-CPU IRQ handler on `IP27_RT_TIMER_IRQ`.
- Risks/study notes: the clock rate is hardcoded through `NSEC_PER_CYCLE = 800`; comments admit this is a heuristic chosen from observed frequencies.
