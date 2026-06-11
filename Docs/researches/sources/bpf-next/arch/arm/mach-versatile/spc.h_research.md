# Research: sources/bpf-next/arch/arm/mach-versatile/spc.h

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-versatile/spc.h`
- Purpose: exported SPC control API for TC2 power-management code.
- Important symbols: init, wakeup IRQ, resume-address, powerdown, and `ve_spc_cpu_in_wfi()` prototypes.
- Dependencies/integration: used directly by `tc2_pm.c`.
- Risks/study notes: no implementation detail here, only the control surface.
