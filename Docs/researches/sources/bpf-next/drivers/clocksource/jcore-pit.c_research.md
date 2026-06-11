# Research: sources/bpf-next/drivers/clocksource/jcore-pit.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/jcore-pit.c`
- Purpose: per-CPU PIT driver for J-Core SoCs, with a nanosecond-based global clocksource/sched_clock and one per-CPU clockevent instance.
- Important symbols: `struct jcore_pit`, `jcore_sched_clock_read()`, `jcore_pit_set()`, `jcore_pit_local_init()`, `jcore_timer_interrupt()`, `jcore_pit_init()`. `enable_val` encodes enable bit, priority, and hardware IRQ selection.
- Dependencies/configuration: OF-mapped MMIO per CPU, a percpu IRQ requested with `request_percpu_irq()`, and CPU hotplug callbacks via `cpuhp_setup_state()`. `clocksource_mmio_init()` is used for the global clocksource.
- Integration role: one shared base provides `REG_SECLO`/`REG_NSEC` timekeeping, while each present CPU gets its own mapped PIT instance for local events. The driver programs interrupt routing based on the mapped hardware IRQ number.
- Risks: per-CPU MMIO mapping failures are logged and skipped rather than aborting; the scheduling clock is assembled from `SECLO` and `NSEC`, so consistency depends on the retry loop; comments note hardware differences between AIC1 and AIC2 routing.
- Study notes: periodic mode reuses `periodic_delta`; one-shot mode disables the PIT in the IRQ handler. The driver treats the PIT as a clocksource in real nanoseconds rather than raw cycles.
