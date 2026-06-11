# Research: sources/bpf-next/arch/loongarch/kernel/reset.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/reset.c`
Purpose: halt, poweroff, and restart machine control. Important symbols are `machine_halt`, `machine_power_off`, `machine_restart`, and exported `pm_power_off`. Dependencies include SMP stop helpers, ACPI/EFI reboot interfaces, PCI wakeup enabling under PM, and idle instruction fallback loops. Integration role: final architecture-specific reboot/poweroff backend after generic reboot preparation. Study note: all terminal paths spin in `idle 0` if firmware reset/poweroff does not take effect.
