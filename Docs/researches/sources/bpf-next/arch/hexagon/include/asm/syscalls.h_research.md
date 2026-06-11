# Research: sources/bpf-next/arch/hexagon/include/asm/syscalls.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/syscalls.h`
Purpose: arch-specific syscall prototypes not covered generically. Key items: declares `sys_hexagon_fadvise64_64`. Dependencies/integration: paired with the implementation in `syscalltab.c`. Risks/study: argument naming reflects split 64-bit ABI packing.
