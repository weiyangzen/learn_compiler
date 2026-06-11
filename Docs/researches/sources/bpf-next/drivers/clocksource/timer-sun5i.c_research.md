# Research: sources/bpf-next/drivers/clocksource/timer-sun5i.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-sun5i.c`
Platform-driver version for Allwinner high-speed timers, supporting a clocksource on timer1 and clockevent on timer0 with clock-rate change notifications. Important symbols are `struct sun5i_timer`, `sun5i_clkevt_sync()`, `sun5i_rate_cb()`, `sun5i_setup_clocksource()`, and `sun5i_setup_clockevent()`; dependencies are devm-managed platform resources, reset control, `devm_clk_notifier_register()`, and module-driver registration. Integration role: unlike the earlier sun4i path, this is a normal probed driver that updates registered timekeeping frequencies if the backing clock changes. Risks/study notes: clocksource unregister/re-register during PRE/POST rate changes could be disruptive, sync compensation remains hardware-specific, and the driver omits sched_clock entirely even though it has a suitable freerunning counter.
