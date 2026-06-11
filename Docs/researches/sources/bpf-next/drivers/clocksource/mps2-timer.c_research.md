# Research: sources/bpf-next/drivers/clocksource/mps2-timer.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/mps2-timer.c`
- Purpose: ARM MPS2 timer support, splitting one instance into a 32-bit down-counting clocksource/sched_clock and another into a periodic/oneshot clockevent.
- Important symbols: `struct clockevent_mps2`, `mps2_sched_read()`, `mps2_timer_set_next_event()`, `mps2_timer_set_periodic()`, `mps2_timer_interrupt()`, `mps2_clocksource_init()`, `mps2_clockevent_init()`.
- Dependencies/configuration: accepts either `clock-frequency` or a DT clock, uses OF IRQ parsing, `clocksource_mmio_init()` with `clocksource_mmio_readl_down()`, and `TIMER_OF_DECLARE`.
- Integration role: `mps2_timer_init()` opportunistically initializes one probed node as the clocksource and another as the clockevent using static `has_clocksource`/`has_clockevent` guards.
- Risks: first-success-wins behavior means probe order matters; each init path maps MMIO and enables a clock but does not show shared-instance coordination beyond the static flags.
- Study notes: the clocksource path disables the timer, loads/reloads `0xffffffff`, enables free-running mode, then publishes both clocksource and sched_clock. The clockevent path keeps a software `clock_count_per_tick` for periodic mode.
