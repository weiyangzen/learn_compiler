# Research: sources/bpf-next/arch/mips/dec/prom/Makefile

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/prom/Makefile`
Purpose: selects which DEC PROM support objects are built into the local PROM library. Key configuration: always builds `init.o memory.o cmdline.o identify.o console.o`; conditionally adds `locore.o` for `CONFIG_CPU_R3000`. Integration: this makefile defines the DEC firmware bootstrap surface consumed by early arch init. Study note: `locore.o` only exists for the R3000 PMAX probing path.
