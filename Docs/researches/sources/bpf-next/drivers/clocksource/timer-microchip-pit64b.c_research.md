# Research: sources/bpf-next/drivers/clocksource/timer-microchip-pit64b.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-microchip-pit64b.c`
A full-featured 64-bit PIT driver that can initialize one instance as clockevent and another as clocksource, with prescaler and gclk/pclk source selection. Key items are `struct mchp_pit64b_timer`, the clksrc/clkevt wrapper structs, atomic 64-bit reads in `mchp_pit64b_cnt_read()`, `mchp_pit64b_init_mode()`, and the split init flow in `mchp_pit64b_dt_init()`; it depends on OF clocks/IRQ/MMIO, sched_clock, delay timer APIs, and custom suspend/resume hooks. Integration role: first matched node becomes clockevent, second becomes clocksource, each carrying copied timer clock state. Risks/study notes: initialization order is global and fragile, clock choice logic is nuanced and hardware-specific, and resource ownership is split across copied structs so lifetime analysis deserves care.
