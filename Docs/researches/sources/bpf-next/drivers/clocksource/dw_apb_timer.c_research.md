# Research: sources/bpf-next/drivers/clocksource/dw_apb_timer.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clocksource/dw_apb_timer.c`
- Purpose/integration: reusable core library for Synopsys DesignWare APB timers, exposing helper constructors for a `clock_event_device` and a `clocksource`.
- Key points/risks/study notes: major symbols are `dw_apb_clockevent_init/register()`, `dw_apb_clocksource_init/register()`, `apbt_enable_int()`, and the free-running oneshot emulation in `apbt_set_oneshot()`. This is infrastructure code used by OF glue and potentially board-specific users, so it is the right place to study register semantics.
