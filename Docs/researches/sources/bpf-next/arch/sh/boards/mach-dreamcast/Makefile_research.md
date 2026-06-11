# Research: sources/bpf-next/arch/sh/boards/mach-dreamcast/Makefile

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/sh/boards/mach-dreamcast/Makefile`
Dreamcast mach build file. It always builds `setup.o` and `irq.o`, and conditionally adds `rtc.o` when `CONFIG_RTC_DRV_GENERIC` is enabled. Integration role is simple mach-specific object selection.
