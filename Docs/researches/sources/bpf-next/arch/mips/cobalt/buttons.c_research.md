# Research: sources/bpf-next/arch/mips/cobalt/buttons.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cobalt/buttons.c`
- Purpose: registers a simple platform device for Cobalt front-panel buttons.
- Important symbols: fixed MMIO resource `0x1d000000-0x1d000003`; initcall `cobalt_add_buttons`.
- Dependencies/config: platform-device core only.
- Integration role: exposes hardware presence to a separate driver by name `"Cobalt buttons"`.
- Risks: no DT/discovery; resource is hard-coded and always registered.
- Study notes: minimal pattern repeated across several Cobalt files: allocate device, add fixed resources, register at `device_initcall`.
