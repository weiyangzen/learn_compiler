# Research: sources/bpf-next/arch/arm/plat-orion/time.c

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/plat-orion/time.c`
Purpose: Orion timer driver implementing sched_clock, delay timer, free-running clocksource, and IRQ-driven clockevent.

Important symbols/configuration: bridge/timer register offsets; global state `bridge_base`, `bridge_timer1_clr_mask`, `timer_base`, `ticks_per_jiffy`; clockevent callbacks `orion_clkevt_next_event`, `shutdown`, `set_periodic`; `orion_time_init()`.

Dependencies: Linux clocksource/clockevents APIs, request_irq, sched_clock, MMIO timer helpers, and delay-timer registration.

Integration role: timer0 becomes a 32-bit down-counting free-running clocksource/sched_clock; timer1 becomes the periodic/oneshot event source driven through the bridge interrupt cause/mask registers.

Risks: global singleton state means only one Orion timer block is supported. `orion_time_init()` logs but otherwise tolerates `request_irq()` failure, leaving partial timer setup possible. The code assumes timer0 counts down and inverts reads with `~readl(...)`.

Study notes: the split between bridge interrupt registers and timer registers is the main hardware-specific nuance. Follow `orion_clkevt_next_event()` to see how one-shot mode arms timer1 and unmasks its bridge interrupt.
