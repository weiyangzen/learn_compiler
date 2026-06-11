# Research: sources/bpf-next/arch/arm/mach-mvebu/kirkwood-pm.h

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/kirkwood-pm.h`
Purpose: tiny feature gate for Kirkwood PM init. Important symbols: `kirkwood_pm_init()` declaration and `CONFIG_PM` stub. Integration role: allows unconditional call sites in `kirkwood.c` while compiling out functionality cleanly. Risks/study notes: the `else` branch uses an empty inline body, so missing PM support silently becomes a no-op.
