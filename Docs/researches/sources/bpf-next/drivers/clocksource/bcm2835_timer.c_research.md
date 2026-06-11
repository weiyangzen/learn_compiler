# Research: sources/bpf-next/drivers/clocksource/bcm2835_timer.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clocksource/bcm2835_timer.c`
- Purpose/integration: Broadcom BCM2835 system timer driver. It uses the free-running low counter as clocksource/sched_clock and compare register 3 as a oneshot clockevent.
- Key points/risks/study notes: `system_clock`, `bcm2835_sched_read()`, `bcm2835_time_set_next_event()`, and the per-instance `struct bcm2835_timer` matter most. The design is intentionally simple and CPU0-centric; only one compare channel is consumed and only the 32-bit low counter is exposed to the generic layers.
