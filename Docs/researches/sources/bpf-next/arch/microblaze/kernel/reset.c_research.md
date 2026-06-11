# Research: sources/bpf-next/arch/microblaze/kernel/reset.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/reset.c`
Fallback machine power/reset operations. `machine_shutdown()`, `machine_halt()`, and `machine_power_off()` just spin after logging; `machine_restart()` delegates to `do_kernel_restart()` then halts if it fails. Integration is generic reboot hooks; there is no platform-specific power control here.
