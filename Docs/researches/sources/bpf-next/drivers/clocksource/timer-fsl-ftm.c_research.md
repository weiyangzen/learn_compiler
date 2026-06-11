# Research: sources/bpf-next/drivers/clocksource/timer-fsl-ftm.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/timer-fsl-ftm.c`
- Purpose: Freescale FlexTimer Module driver using one FTM instance as a 16-bit clocksource/sched_clock and another as a periodic/oneshot clockevent.
- Important symbols: `struct ftm_clock_device`, `ftm_counter_enable()/disable()`, `ftm_set_next_event()`, `ftm_evt_interrupt()`, `ftm_clocksource_init()`, `ftm_clockevent_init()`, `ftm_calc_closest_round_cyc()`.
- Dependencies/configuration: OF MMIO for separate source/event bases, one IRQ, two clock pairs named `ftm-evt-counter-en`/`ftm-evt` and `ftm-src-counter-en`/`ftm-src`, and optional big-endian register access.
- Integration role: init maps both bases, resolves clocks, picks the smallest prescaler that keeps `periodic_cyc` within 16 bits, registers the source and event roles, then enables the counters.
- Risks: global `priv` singleton; maximum clockevent delta is only `0xffff`; `ftm_set_next_event()` assumes disabling the counter is enough to latch `MOD`. Source and event use separate bases but share global config state.
- Study notes: the clocksource path sets `CNTIN=0`, `MOD=~0`, resets the counter, then registers `sched_clock` and a 16-bit `clocksource_mmio` up-counter. Clockevent periodic mode is implemented on top of the oneshot path by reusing `periodic_cyc`.
