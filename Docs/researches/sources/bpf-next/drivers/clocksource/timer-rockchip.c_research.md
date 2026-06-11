# Research: sources/bpf-next/drivers/clocksource/timer-rockchip.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-rockchip.c`
Implements Rockchip timers by letting one timer instance become the clockevent and another become the clocksource. Important symbols are `struct rk_timer`, `rk_timer_probe()`, `rk_clkevt_init()`, `rk_clksrc_init()`, and the control-register variant switch for RK3399; dependencies are OF named clocks (`pclk`, `timer`), MMIO, IRQ registration, and sched_clock. Integration role: first successful probe initializes a dynamic-IRQ periodic/oneshot event device, second initializes the free-running down-counting clocksource. Risks/study notes: init order is encoded via static `rk_clkevt`/`rk_clksrc` sentinels, only one source and one event are accepted, and sched_clock reads only the low 32 bits of what appears to be a split counter.
