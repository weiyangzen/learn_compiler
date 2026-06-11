# Research: sources/bpf-next/drivers/clocksource/arm_global_timer.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clocksource/arm_global_timer.c`
- Purpose/integration: Cortex-A9 global timer driver providing a 64-bit clocksource plus per-CPU clockevent devices, with parent-clock notifier support to survive frequency changes.
- Key points/risks/study notes: key symbols are `gt_compare_set()`, `gt_clocksource`, `gt_clockevent_interrupt()`, the prescaler helpers, and `gt_prescaler_configs[]` which includes `xlnx,zynq-7000`. Risks are mostly around frequency-change coordination: the notifier rejects new rates that cannot be matched by the prescaler mask.
