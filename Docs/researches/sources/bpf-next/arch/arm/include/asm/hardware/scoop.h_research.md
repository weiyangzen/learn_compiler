# Research: sources/bpf-next/arch/arm/include/asm/hardware/scoop.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/hardware/scoop.h`
Purpose: register definitions and platform data for Sharp SCOOP devices. Important symbols are register offsets, power/GPIO bits, `struct scoop_config`, PCMCIA linkage structs, global `platform_scoop_config`, and simple read/write/reset helpers. Integration role is board support for GPIO and PCMCIA/power control on Sharp handhelds. Risks/study: many semantics are board-specific via platform callbacks.
