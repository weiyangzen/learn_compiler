# Research: sources/bpf-next/arch/arm/mach-sa1100/h3xxx.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/h3xxx.c`
- Purpose: common support for iPAQ H3100/H3600 family: flash, UART PM/wake behavior, EGPIO expander, GPIO keys, micro-ASIC device, PCMCIA/UART GPIO lookup tables, IO mapping, and machine-wide initialization helpers.
- Dependencies/integration: board files like `h3600.c` call `h3xxx_map_io()`/`h3xxx_mach_init()`, while generic SA11x0 helpers register devices. Risks: UART PM path requests/frees GPIO on each state change, several global register defaults are hard-coded, and PCMCIA/UART lookup tables rely on exact device IDs.
