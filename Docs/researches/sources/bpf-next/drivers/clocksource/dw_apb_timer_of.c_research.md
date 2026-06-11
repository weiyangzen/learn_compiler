# Research: sources/bpf-next/drivers/clocksource/dw_apb_timer_of.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clocksource/dw_apb_timer_of.c`
- Purpose/integration: OF wrapper for the DesignWare APB timer core. It maps resources, handles resets/clocks, and decides which discovered timer instance becomes clockevent versus clocksource.
- Key points/risks/study notes: `timer_get_base_and_rate()`, `add_clockevent()`, `add_clocksource()`, and `init_sched_clock()` are the key helpers. The `num_called` dispatch is order-dependent: first matching node becomes clockevent, second becomes clocksource, later nodes become extra clockevents.
