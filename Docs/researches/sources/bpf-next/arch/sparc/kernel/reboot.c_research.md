# Research: sources/bpf-next/arch/sparc/kernel/reboot.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/reboot.c`
- Purpose: reboot, halt, and poweroff implementation for the non-32-bit path shown here.
- Important symbols: `scons_pwroff`, exported `pm_power_off`, `machine_power_off()`, `machine_halt()`, `machine_restart()`.
- Dependencies/integration: uses PROM reboot/halt APIs and `of_console_device` type to gate poweroff on serial-console systems.
- Risks/study notes: poweroff is intentionally suppressed for serial-console boxes unless `scons_pwroff` is enabled; `machine_restart()` sanitizes `reboot_command` by trimming a newline before issuing firmware resets.
