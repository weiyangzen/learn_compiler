# Research: sources/bpf-next/arch/mips/include/asm/mach-pic32/spaces.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-pic32/spaces.h`
Purpose: PIC32 physical memory offset override for `CONFIG_PIC32MZDA`. It sets `PHYS_OFFSET = 0x08000000` before generic spaces. Risks/study: only one SoC variant is handled here.
