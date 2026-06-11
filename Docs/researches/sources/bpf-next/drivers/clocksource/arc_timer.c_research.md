# Research: sources/bpf-next/drivers/clocksource/arc_timer.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clocksource/arc_timer.c`
- Purpose/integration: ARC timer support covering 64-bit GFRC/RTC clocksources, 32-bit TIMER1 clocksource, and TIMER0 clockevent. It registers via `TIMER_OF_DECLARE()` and CPU hotplug callbacks.
- Key points/risks/study notes: `arc_get_timer_clk()` provides the shared clock rate; `arc_cs_setup_*()` choose which counter variant is usable based on hardware and SMP status. The visible init sequencing is order-sensitive: `arc_of_timer_init()` uses a static `init_count` to assign the first node to clockevent setup and the next to clocksource setup.
