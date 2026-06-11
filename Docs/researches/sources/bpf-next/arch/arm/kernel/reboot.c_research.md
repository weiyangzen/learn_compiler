# Research: sources/bpf-next/arch/arm/kernel/reboot.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/reboot.c`
- Purpose: generic ARM restart/halt/poweroff and soft-restart machinery.
- Important symbols/config: `pm_power_off`, temporary `soft_restart_stack`, internal `__soft_restart()`, `_soft_restart()`, `soft_restart()`, `machine_shutdown()`, `machine_halt()`, `machine_power_off()`, `machine_restart()`.
- Dependencies: idmap/reboot MMU helpers, cache flush, CPU reset entry, SMP stop/shutdown helpers, outer cache disable.
- Integration role: used by kexec and generic reboot flows to stop secondaries, switch to identity mappings, and jump into low-level reset code.
- Risks: after stack switch current-task references are invalid; SMP restart requires platform HW restart to reset all CPUs together; infinite loops on failure are deliberate.
- Study notes: `_soft_restart()` optionally disables L2 only when the caller knows it is the last online CPU.
