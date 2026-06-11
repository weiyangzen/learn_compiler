# Research: sources/bpf-next/drivers/clocksource/timer-nxp-stm.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-nxp-stm.c`
Implements the NXP STM as both clocksource and per-CPU clockevent, intended for SoCs with multiple STM instances. Important symbols are `struct stm_timer`, per-CPU `stm_timers`, `nxp_stm_module_get/put()` reference counting, `nxp_stm_clocksource_init()`, `nxp_stm_clockevent_per_cpu_init()`, and the platform `probe`; dependencies are platform-managed resources, CPU hotplug, sched_clock, and multiple compare/capture registers. Integration role: each probed STM becomes both a registered clocksource and a CPU-assigned clockevent until `num_possible_cpus()` instances are filled. Risks/study notes: global `stm_instances` ordering matters, oneshot is emulated by disabling channel 0 after interrupt because hardware keeps running, and shared-module refcounting is central to suspend/runtime correctness.
