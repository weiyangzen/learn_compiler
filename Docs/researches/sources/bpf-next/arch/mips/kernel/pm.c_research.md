# Research: sources/bpf-next/arch/mips/kernel/pm.c

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/pm.c`
Purpose: CPU PM notifier that preserves/restores generic CPU execution state across power transitions.

Important symbols/configuration: `mips_cpu_save`, `mips_cpu_restore`, `mips_pm_notifier`, global `mips_static_suspend_state`, `arch_initcall(mips_pm_init)`.

Dependencies/integration: Hooks Linux `cpu_pm` notifier chain; touches FPU, DSP, ASID, UserLocal, and watch registers.

Risks: Restore path assumes current thread/mm state is valid after PM transition; missing restore of any arch state here would affect all low-power flows that rely on generic CPU PM.

Study notes: This is the generic per-CPU context side; `pm-cps.c` handles deeper CPS platform sequencing.
