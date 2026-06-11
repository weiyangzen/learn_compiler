# Research: sources/bpf-next/drivers/clocksource/arm_arch_timer.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clocksource/arm_arch_timer.c`
- Purpose/integration: the main ARM architected timer driver, covering clocksource registration, per-CPU clockevents, DT/ACPI probing, event stream support, erratum handling, and KVM/PTP integration.
- Key points/risks/study notes: important symbols are `arch_timer_rate`, `arch_timer_ppi[]`, `arch_timer_read_counter`, `clocksource_counter`, `ool_workarounds[]`, and the DT/ACPI init paths. The main study area is control-flow complexity: PPI selection, secure/physical/virtual timer choice, VDSO mode changes, and per-CPU/global erratum handling all interact.
