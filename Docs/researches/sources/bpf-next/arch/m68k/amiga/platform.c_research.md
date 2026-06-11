# Research: sources/bpf-next/arch/m68k/amiga/platform.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/amiga/platform.c`
- Purpose: registers platform devices/resources for Amiga buses and on-board peripherals.
- Important symbols: `amiga_init_bus()` publishes Zorro memory windows; `amiga_init_devices()` registers video, audio, floppy, SCSI, IDE, keyboard, mouse, serial, parallel, and RTC devices using `platform_device_register_simple()`.
- Dependencies: optional `CONFIG_ZORRO`, hardware-presence bits from `amiga_hw_present`, Zorro autoconfig inventory, and Gayle IDE platform data structs.
- Integration role: bridges low-level hardware detection in `config.c` to generic driver binding through platform devices.
- Risks/study notes: device presence sometimes depends on both built-in hardware flags and specific Zorro card detection. Error handling returns on first failed registration, so later devices may not appear if an earlier platform device creation fails.
