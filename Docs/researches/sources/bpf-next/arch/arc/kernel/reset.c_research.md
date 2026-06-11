# Research: sources/bpf-next/arch/arc/kernel/reset.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/reset.c`
This provides minimal machine power control hooks: `machine_halt()` executes `flag 1`, while `machine_restart()` and `machine_power_off()` currently just log or fall through to halt. It exports `pm_power_off`. Integration role is kernel reboot/shutdown plumbing for ARC platforms lacking richer reset support. Risk: restart is effectively stubbed, so actual platform reboot behavior must be supplied elsewhere.
