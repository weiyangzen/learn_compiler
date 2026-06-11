# Research: sources/bpf-next/arch/arm/mach-sa1100/assabet.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/assabet.c`
- Purpose: full Assabet board file: board-control-register GPIO backend, codec/video reset handling, ADV7171 bit-banged writes, flash partitions, MCP/UCB1x00/LCD setup, fixed regulator and GPIO lookup tables, serial quirks, early SCR probing, IO maps, and `MACHINE_START`.
- Dependencies/integration: heavily depends on SA1100 raw GPIO/clock registers, board-specific BCR macros, SA11x0 generic registration helpers, and optional Neponset support. Risks: much logic is timing-sensitive and stateful (`codec_nreset`, manual GPIO toggling, early SCR probing before paging), with bootloader assumptions called out in comments.
