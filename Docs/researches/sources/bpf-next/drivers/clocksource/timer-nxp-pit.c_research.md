# Research: sources/bpf-next/drivers/clocksource/timer-nxp-pit.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-nxp-pit.c`
Provides NXP PIT support with one channel as clocksource and another as per-CPU clockevent, plus a platform-driver path for multi-instance SoCs like S32G2. Important symbols are `struct pit_timer`, per-CPU `pit_timers`, `pit_clocksource_init()`, `pit_clockevent_per_cpu_init()`, `pit_clockevent_starting_cpu()`, and the `pit_timer_data` match table; dependencies are OF clock/MMIO/IRQ helpers, CPU hotplug, and platform-driver probing. Integration role: channel 2 is reserved for clocksource/sched_clock, channel 3 for the CPU-local event device, and the number of PIT instances can be increased by compatible data. Risks/study notes: per-CPU mapping is based on probe order via `pit_instances`, oneshot is emulated in software because hardware auto-reloads, and error paths need close reading because resources span clocksource, IRQ affinity, and hotplug state.
