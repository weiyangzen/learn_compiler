# Research: sources/bpf-next/drivers/clocksource/timer-versatile.c

Source group: `group-001199-9c5811301b9e`
Grouped report: `Docs/researches/groups/group-001199-9c5811301b9e_research.md`

## `sources/bpf-next/drivers/clocksource/timer-versatile.c`
- Purpose: tiny sched_clock-only initializer for Versatile/VExpress sysreg blocks.
- Important symbols: `versatile_sys_24mhz` caches the MMIO pointer; `versatile_sched_clock_init()` ioremaps the sysreg block, points at offset `SYS_24MHZ`, and registers a 32-bit 24 MHz sched_clock reader.
- Dependencies: OF MMIO mapping and `sched_clock_register()`.
- Integration role: early timer bootstrap via `TIMER_OF_DECLARE()` for `"arm,vexpress-sysreg"` and `"arm,versatile-sysreg"`.
- Risks: this file does not register a clocksource or clockevent, only sched_clock; `of_node_clear_flag(node, OF_POPULATED)` deliberately reopens the node for a later full driver probe.
- Study notes: useful as a reference for the smallest possible `TIMER_OF_DECLARE()` implementation.
