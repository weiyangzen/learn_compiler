# Research: sources/bpf-next/drivers/clocksource/timer-msc313e.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-msc313e.c`
Supports MStar/SigmaStar 16+16-bit timer blocks, using the first compatible hit for clocksource and later hits for clockevents. Important pieces are `msc313e_timer_setup()`, `msc313e_timer_current_value()`, `msc313e_clksrc_init()`, `msc313e_clkevt_init()`, and special clock-divider handling for `"sstar,ssd20xd-timer"`; dependencies are `timer-of.h`, sched_clock, optional ARM delay support, and DT compatibility checks. Integration role: clocksource runs the timer continuously, while clockevents are allocated per later node via dynamically allocated `timer_of` objects. Risks/study notes: init ordering is encoded in static `num_called`, clocksource read combines two 16-bit registers under local IRQ disable, and the divided-clock compatible mutates `timer_of` rate/period after generic init.
