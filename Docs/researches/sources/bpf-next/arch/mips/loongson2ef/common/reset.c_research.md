# Research: sources/bpf-next/arch/mips/loongson2ef/common/reset.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/reset.c`
Purpose: generic reboot/poweroff/halt wiring for Loongson2EF. `loongson_reboot()` jumps to `LOONGSON_BOOT_BASE` (with an alternate assembly path under `CONFIG_CPU_JUMP_WORKAROUNDS`), while init registers `_machine_restart`, `_machine_halt`, and `pm_power_off`. Integration role is generic reset entry that defers board-specific preparation to `mach_prepare_reboot()`/`mach_prepare_shutdown()`.
