# Research: sources/bpf-next/arch/arm/mach-mvebu/kirkwood-pm.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/kirkwood-pm.c`
Purpose: Kirkwood standby-only suspend support. Important symbols: `kirkwood_low_power()`, `kirkwood_suspend_enter()`, `kirkwood_suspend_ops`, `ddr_operation_base`, `memory_pm_ctrl`; it writes all-ones to memory PM control, puts DDR into self-refresh (`0x7`), executes `cpu_do_idle()`, then restores the old PM register. Dependencies: Linux suspend core, MMIO, `DDR_OPERATION_BASE` and `MEMORY_PM_CTRL_PHYS` from `kirkwood.h`. Integration role: `kirkwood_pm_init()` maps two 4-byte registers and installs suspend ops during board init. Risks/study notes: no `ioremap()` failure handling; only `PM_SUSPEND_STANDBY` is supported, so deeper suspend is intentionally absent.
