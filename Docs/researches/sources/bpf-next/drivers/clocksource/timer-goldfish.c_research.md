# Research: sources/bpf-next/drivers/clocksource/timer-goldfish.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/timer-goldfish.c`
- Purpose: Goldfish virtual timer driver providing a 64-bit clocksource and a one-shot alarm-based clockevent.
- Important symbols: `struct goldfish_timer`, `goldfish_timer_read()`, `goldfish_timer_set_oneshot()`, `goldfish_timer_next_event()`, `goldfish_timer_irq()`, `goldfish_timer_init()`.
- Dependencies/configuration: depends on Goldfish register definitions from `clocksource/timer-goldfish.h` and `linux/goldfish.h`, plus a provided MMIO base and IRQ from outside this file.
- Integration role: allocates a per-device structure, reserves the MMIO resource, registers a 64-bit clocksource at 1 GHz (`NSEC_PER_SEC`), requests the IRQ, and registers a one-shot clockevent.
- Risks: no DT/platform discovery here; caller must provide base + IRQ correctly. Clocksource flags are `0` rather than explicitly continuous. Error paths leak some earlier allocations/resource reservations.
- Study notes: the timer exposes current time through separate low/high registers, where reading low latches high. Alarm programming writes a 64-bit absolute deadline split into high/low halves.
