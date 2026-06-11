# Research: sources/bpf-next/arch/mips/include/asm/mach-ip28/spaces.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ip28/spaces.h`
Purpose: IP28 RAM offset override. It sets `PHYS_OFFSET` to `0x20000000` before including generic spaces. Risks/study: otherwise inherits standard MIPS space behavior.
