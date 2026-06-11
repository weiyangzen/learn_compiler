# Research: sources/bpf-next/include/linux/reboot.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/reboot.h`
Purpose: central kernel reboot/poweroff/restart declarations plus the newer sys-off handler API. It defines reboot modes/types, notifier registration, architecture hooks, orderly shutdown helpers, and hardware-protection triggers.

Important symbols/config: `enum reboot_mode`, `enum reboot_type`, `enum sys_off_mode`, `struct sys_off_data`, and sys-off priorities (`SYS_OFF_PRIO_*`) shape most integration. `register_sys_off_handler()`/`devm_register_*` abstract restart/poweroff handlers with sleepability determined by mode comments.

Dependencies/integration: depends on notifier infrastructure, device-managed registration, arch-specific `machine_*` hooks, and firmware/platform shutdown code. The header is also the public contract for emergency paths like `emergency_restart()` and `hw_protection_trigger()`.

Risks/study notes: pay attention to sleepability constraints in sys-off modes and to the separation between prepare-vs-final restart/poweroff phases.
