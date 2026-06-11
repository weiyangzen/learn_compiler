# Research: sources/bpf-next/arch/csky/kernel/power.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/power.c`
Exports `pm_power_off` and implements `machine_power_off`, `machine_halt`, and `machine_restart` by disabling interrupts, calling generic reboot helpers, then executing `bkpt`. The breakpoint acts as a terminal stop if firmware does not reset/power off cleanly.
